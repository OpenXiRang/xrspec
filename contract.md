# 契约规范 v2.0

IP 不含任何总线代码。它暴露总线中立的契约，绑定发生在集成时。这样加一种总线是加**一个适配器**，而不是在每个 IP 里加一层包装——`N + M` 而不是 `N × M`。

契约分两侧：**被访问**的一侧与**发起访问**的一侧。绝大多数外设只有前者；核、DMA、缓存两者都有。

---

## 一、被访问的一侧：`RegIf`

```bsv
typedef struct {
  Bit#(aw)           addr;
  Bool               write;
  Bit#(dw)           wdata;
  Bit#(TDiv#(dw, 8)) wstrb;
} RegReq#(numeric type aw, numeric type dw) deriving (Bits, FShow);

typedef struct {
  Bit#(dw) rdata;
  Bool     err;
} RegRsp#(numeric type dw) deriving (Bits, FShow);

interface RegIf#(numeric type aw, numeric type dw);
  method ActionValue#(RegRsp#(dw)) access(RegReq#(aw, dw) r);
endinterface
```

**一次访问一个方法，同拍给结果。** 写与读走同一个方法，因为总线本来就是一次事务做一件事，拆成两个带守卫的方法会成守卫环——零等待的绑定器要在同一拍先发请求再取响应，bsc 报 G0035，编译不过。

字节选通 `wstrb` 由 `applyStrb` 统一处理，绑定器与 IP 共用同一份，避免各写一份写错。

### 形态由「谁消费」决定

| 消费者 | 形态 | 相对代价 |
|:--|:--|--:|
| **引脚绑定器**（方法驱动） | `RegIf`，扁平的 `always_ready` 方法 | **1×** |
| **规则驱动的主设备** | `Server` / `Client` + `Get` / `Put` | **2.55–3.19×** |

选错不只是贵：组合形态被规则消费会成调度环，规则永不触发（bsc 报 G0021）。反过来，用 `Server` 去接一个简单寄存器外设，白付两倍半。

`Server` 的 FIFO 选型再差 25%：`mkFIFOF1` 最省，默认的 `mkFIFOF`（深 2）最贵。

---

## 二、发起访问的一侧：`RegManager`

```bsv
interface RegManager#(numeric type aw, numeric type dw);
  (* always_ready *) method Bool                valid;
  (* always_ready *) method RegReq#(aw, dw)     req;
  (* always_ready, always_enabled *) method Action ready(Bool r);
  (* always_ready, always_enabled *) method Action resp(Bool v, RegRsp#(dw) x);
endinterface
```

**举手—授予**：发起方举着 `valid` 不放，直到 `ready` 回来；`ready` 与响应同拍到。授予之后到 `valid` 落下之前那一段，仲裁不再看它，免得同一个请求做两遍。

形态与被访问的一侧一样是扁平的——实测 `Server` 在小模块上贵 39.3%，而这里同样不需要它的排队语义。核的取指与访存各一口，DMA 的搬运一口，都用它。

`ready` 与 `resp` 是 `always_enabled` 的**输入**：集成方每拍都得给，没轮到就给 `False`。这条约束会传染到装配的写法——见 `ip.md` 的「装配」一节。

---

## 二之二、答不上来的一侧：`RegTarget`

```bsv
interface RegTarget#(numeric type aw, numeric type dw);
  (* always_ready, always_enabled *) method Action req(Bool valid, RegReq#(aw, dw) r);
  (* always_ready *) method Bool        ready;      // 这一拍收得下吗
  (* always_ready *) method Bool        rspValid;   // 这一拍有答复吗
  (* always_ready *) method RegRsp#(dw) rsp;
endinterface
```

`RegIf` 的 `access` 是一次就答的动作值，说不出「这次答不上来，等我几拍」。同步存储（SRAM 宏、ROM 宏）与缓存缺失都是那个形状，**这是扁平契约第一次不够用的地方**。`RegTarget` 与 `RegManager` 四个方法一一对偶，答不上来就把 `ready` 拉低。

不上整套 `Server`：实测它在小模块上贵 39.3%，而这里要的不是排队与背压的全套语义，只是一个「还没好」的信号。

**约定**：发起方在收到答复之前把 `valid` 与 `req` 顶着不动，所以「收到答复」就意味着「请求已被接收」——只做一次一笔的发起方可以不看 `ready`。反过来，**目标收下一笔之后必须挡住后续的 `valid`，直到答完**，否则同一笔会被做两遍。

**怎么接**：一个发起方对一个目标用 `mkPipe`；多个发起方共用一个目标用 `mkArb`（轮转，一笔在途期间不换人）；地址图用 `mkFabricT`——零等待的设备照旧同拍答，只有慢的那几个付停顿的代价。

### 实现这个契约的两条硬规矩

**其一，发与收必须是两条规则。** 有的目标答复是从请求组合出来的（混合地址图里零等待的设备就是当拍答完），它的 `rspValid` 读的正是 `req` 写的那条线；同一条规则里又写又读，bsc 判并行冲突（G0004）。**拆开不多花一拍**——两条规则仍在同一拍跑。拆的时候还有第二个坑：收那一条**不许读发那一条会写的量**，否则两条互为前后，bsc 判其中一条永不触发，**表现是相位卡死而不是报错**。

**其二，状态只有一条规则写，方法只发线。** 方法与规则共用状态时，`ready`（读方法要写的端口，于是调用者在前）与 `rspValid`（由方法与规则共同驱动，于是调用者在后）会对调用者提出相反的次序要求，而发起方两个都要读——那条规则于是永不触发。把写状态收进唯一一条排在最后的规则，次序就唯一了：驱动 < 调用方 < 更新。

---

## 三、没有控制口：`shape: none`

核不是总线从设备。它的 CSR 空间是自己用的，引到顶层会让「规则用」与「外面用」抢同一个方法——**bsc 的处置是把规则整条丢掉**，只给一句告警而不是报错。

```yaml
contract:
  ctrl: { shape: none, aw: 12, dw: 32 }
```

这样声明之后：中立顶层不出这个子接口，扁平化直接拒绝（它不是总线从设备），装配也不把它放进地址图。

---

## 四、中断线可以有多根

```yaml
contract:
  irq:
    - { name: irqs, kind: level, width: harts }
```

`width` 可以写旋钮名，求解后取值。每核一根（`mbox`）、每通道一根、三组各按核宽（`aclint`）都靠它表达。装配里多根合成一根送译码，完整向量另引到顶层交给中断控制器。

不写 `width` 就是单根，方法类型是 `Bool`。

---

## 五、角色特化用零宽类型

```bsv
typedef Waist#(aw, dw, 0, 0) RegSub;   // 突发长度与 ID 零宽
typedef Waist#(aw, dw, 8, 4) MemSub;   // 真实突发与 ID
```

`Bit#(0)` 在 BSV 中合法且占 0 位。**用不到的字段在硬件上不存在——不是被优化掉，是根本没生成。**

边界条件：零宽或静态接常量免费；**真的实现通用语义要付钱**。让寄存器外设去走突发地址，实测 +21.6%。所以角色决定字段存不存在，存在了就得实现，不实现就该零宽。

---

## 六、数据流契约：`StreamSrc` 与 `StreamSnk`

无地址、带背压与帧边界的数据面走扁平零开销流契约（全部方法 `always_ready`，无 `Get`/`Put` 隐式队列开销），语义对齐 AXI4-Stream 的 `tdata` / `tkeep` / `tlast` / `tuser`：

```bsv
typedef struct {
  Bit#(dw) data;
  Bit#(kw) keep;
  Bool     last;
  Bit#(uw) user;
} BeatU#(numeric type dw, numeric type kw, numeric type uw) deriving (Bits, Eq, FShow);

typedef BeatU#(dw, kw, 0) Beat#(numeric type dw, numeric type kw);

interface StreamSrc#(numeric type dw, numeric type kw);
  (* always_ready *) method Bool           valid;
  (* always_ready *) method Beat#(dw, kw)   data;
  (* always_ready, always_enabled *) method Action ready(Bool r);
endinterface

interface StreamSnk#(numeric type dw, numeric type kw);
  (* always_ready, always_enabled *) method Action beat(Bool v, Beat#(dw, kw) b);
  (* always_ready *) method Bool ready;
endinterface
```

`uw=0` 时 `user` 占 0 位不生成硬件；需携带帧起始、错误或通道号（`dvp`、`lcdc`、`emac`、`i2s`）时使用 `BeatU#(dw, kw, uw)`。USB、串口、SPI、以太网帧通路通过 `mkStreamConnect` / `mkStreamSkid` / `mkStreamFifo` / `mkStreamCdc` / `mkStreamGearbox` 直连，不经寄存器总线中转。

---

## 七、存储突发契约：`MemManager` 与 `MemTarget`

带突发长度、事务 ID、原子排他与保护属性的存储访问面（缓存填充、DMA 搬运、NPU/GPU 访存）使用 `MemManager` 与 `MemTarget`：

```bsv
typedef struct {
  Bit#(aw)           addr;
  Bool               write;
  Bit#(dw)           wdata;
  Bit#(TDiv#(dw, 8)) wstrb;
  Bit#(8)            len;     // 突发拍数 - 1（0 表示单拍）
  Bit#(3)            size;    // log2(字节数)
  Bit#(2)            burst;   // 0=FIXED, 1=INCR, 2=WRAP
  Bit#(iw)           id;
  Bool               last;
  Bool               lock;    // 排他访问（LR/SC / AXI4 AxLOCK）
  Bit#(5)            amo;     // 原子操作码（不用时归零）
  Bit#(3)            prot;    // 特权/安全/指令保护属性
  Bit#(4)            cache;   // 缓存属性
} MemReq#(numeric type aw, numeric type dw, numeric type iw) deriving (Bits, FShow);

typedef struct {
  Bit#(dw) rdata;
  Bool     err;
  Bool     last;
  Bit#(iw) id;
  Bool     excl;              // 排他成功标志（EXOKAY）
} MemRsp#(numeric type dw, numeric type iw) deriving (Bits, FShow);
```

`MemManager` 与 `MemTarget` 保持与 `RegManager` / `RegTarget` 相同的扁平举手—授予时序语义；多主控原子排他由 `hwcore` `mkExclMonitor` 裁决，完整 AXI4/AXI5/TL-UH 通过对应适配器接入。

---

## 八、工业级补充契约（v1.0）

### 跨平面完成序铁律（`XR-ORD-001`）

凡同时拥有主动写口（`MemManager` / `StreamSrc`）与事件中断口（`irq`）的 IP（如 `dma`、`emac`、`sdhci`、`usb2`、`crypto`、`npu`），**必须在目标端返回写完成应答（`rspValid && last`）之后才可置位完成状态与 `irq`**。严禁在写请求刚发出时提前报中断，否则核侧 ISR 会读到尚未落盘的旧内存。

### 零等待包装 `asTarget` 与总线超时保护 `mkRegTimeout`

- **`asTarget`**：将零等待 `RegIf` 包成 `RegTarget` 时，必须带 1 拍应答保持寄存器，确保发起方在被阻塞期间不丢应答。
- **`mkRegTimeout`**：在慢总线或片外从机边界提供可配置超时周期数；超时未回 `rspValid` 时自动向上游返回 `err: True`（映射 `PSLVERR`/`SLVERR`）并置位超时标志，防止单外设挂死拖垮整颗 CPU。

### 时钟复位、可测性与焊盘控制契约

- **`DftIfc`**：包含 `scan_mode`、`scan_en`、`rst_bypass`、`mbist_en`；综合视图下所有内部衍生复位与门控时钟（`ClkRst.bsv` 的 `mkRstSync`、`mkTechCg`、`mkClkMux`）必须受 `DftIfc` 旁路控制（`XR-DFT-001`）。
- **`PadCtl#(n)`**：工艺无关焊盘控制接口（`ie`、`oe`、`od`、`pu`、`pd`、`schmitt`、`ds`、`analog`），对齐 `pinmux` 与 `TechPad` 焊盘单元，不泄漏工艺原语名进叶子 IP。

---

## `xrabi` 三子层细腰体系

正式 v3 将抽象细腰收束于 `L1 xrabi`，按「通道原语 -> 协议与物理面 -> 角色插座」三层逐级收敛。

### 子层 1A：三档分级通道代数 `ChanABI`

保留简单外设 `1x` 零等待低面积特性，同时为复杂通路提供弹性与信用流统一函子：

```haskell
class ZeroWaitChan c req rsp | c -> req rsp where
  access :: c -> req -> ActionValue rsp

class ElasticChan c t | c -> t where
  canEnq :: c -> Bool
  enq    :: c -> t -> Action
  canDeq :: c -> Bool
  first  :: c -> t
  deq    :: c -> Action

class CreditChan c t (vc :: #) | c -> t vc where
  sendFlit :: c -> Bit#(TLog#(vc)) -> t -> Action
  retCred  :: c -> Bit#(TLog#(vc)) -> Action
```

`ZeroWaitChan ⊂ ElasticChan ⊂ CreditChan` 与 `SysAtom`（锁、屏障、事务原子）共同构成 `L2` 四大微原语仓（`xrmath`、`xrchan`、`xrtrust`、`xrphy`）的唯一契约基底；跨时钟域 `mkChanCdc`、降泡 `mkChanSkid`、切点 `mkChanCut` 与轮转仲裁只实现并证明一次。

### 子层 1B：八平面显式嵌入、三档总线类与 `TechABI` 六物理插座

| 平面 | 接口成员 | 典型用途 |
| :--: | :--: | :--: |
| 事务细化链 | `StreamIf` / `RegIf` / `RegTarget` / `MemIf` / `CohIf` + 显式嵌入 `asTarget`、`asMem`、`asCoh` + 三档总线类 `Bus`、`MemBus`、`CohBus` | 流、零等待寄存器、多拍目标、突发 ID 原子、全一致性缓存（禁止经单笔 `Bus` 静默压扁突发） |
| 正交片间平面 | `D2DIf` | UCIe / BoW 2.5D 与 3D 芯粒互连隧道 |
| 正交事件平面 | `EventIf` | 中断向量、`MSI` 与双轨告警对 `AlertPair` |
| 正交系统平面 | `SysIf` | 时钟门控、复位、功耗状态与可测性 `DftIfc` |
| 正交引脚平面 | `PadIf` | `PadCtl` 与片外物理管脚协议视图 |
| 物理目标插座 | `TechSram` \| `TechPad` \| `TechClk` \| `TechPwr` \| `TechPhy` \| `TechFlow` | 解耦具体 PDK / FPGA / 仿真模型的 `TechABI` 六插座 |

依据 **`XR-DIP-001`**，任何 `L4` 硅片组件仓在生产 `deps:` 中不得直接依赖总线协议仓（`amba`、`tilelink`、`wishbone`、`obi`、`avalon`、`ucie`），总线扁平化与对比验证适配器一律移入 `dev_deps:`。

### 子层 1C：分级角色插座与多语言原生接口头

- **分级角色插座 `SocketABI`**：`CoreSocket` 按复杂度分三档——`Tier-M`（微核零额外门开销）、`Tier-A`（应用核突发与原子访存）、`Tier-S`（超标量多核原生 `CohIf` 与紧耦合通道 `RoCC`/`CV-X-IF`/`HWPE`）；并辅以 `AccelSocket`、`DeviceSocket`、`SubsysSocket` 与 `DieSocket`，对齐 `tile -> die -> package` 三级空间层级。
- **全语言同源接口头 `PolyglotABI`**：`XIR-ABI` 从同一份契约同步投影为 **BH/BSV** `interface`、**SystemVerilog** `interface + modport`、**Verilog** 扁平端口头、**VHDL-2008/2019** `record + view`、**Chisel/SpinalHDL** `Bundle`、**Amaranth** `Signature` 与 **CIRCT/ESI** 外部模块声明，使十一类 HCL/HDL 共享零胶水集成语义。

---

## 形式化时序切点、无死锁分层与因果序法则

| 规范号 | 形式化不变式与静动态判据 | 工程根治对象 |
| :--: | :--: | :--: |
| `XR-SCHED-001` | 发起方自 `valid` 举手拍起稳态保持请求直到握手成功；`valid` 严禁组合依赖对端 `ready` | 根治反压组合环与中途撤回请求 |
| `XR-SCHED-002` | `RegTarget`/`MemTarget` 内核状态仅允许由唯一终端规则更新，接口方法只驱动无冲突连线 | 根治多规则读写冲突导致的静默锁死 |
| `XR-SCHED-003` | 对端口暴露两比特组合依赖签名 $\sigma = (\text{req}\to\text{rdy}, \text{req}\to\text{rsp})$；求解器对实例连接图做有向环检测并强制插入最小切点集（`mkChanCut`/`mkStreamSkid`） | 在编译求解期跨语言根治单测全绿、装进 SoC 才出现的 `G0021` 调度环 |
| `XR-ORD-001` | 具备主动写口与中断口的 IP，须在对端返回写完成应答后方能置位完成态与触发中断 | 根治核侧 ISR 读到尚未落盘的旧内存 |
| `XR-ORD-002` | 多通道读写混行引擎与 `DOORBELL` 事件之间须显式插入写入完成栅栏（Fence） | 根治门铃先于 DMA 描述符写落盘导致的伪中断竞态 |
| `XR-NOC-001` | 片上网络通道依赖图无环且严格满足消息类虚通道偏序：`Req < Resp`（非一致至少 2 VC）或 `Req < Probe < Grant < Finish`（一致 3–5 VC），接收端无条件排空响应流 | 在架构级数学根治协议级请求-响应互锁死锁 |
| `XR-CDC-001` | 跨异步时钟域连接必须先插入格雷码异步 FIFO（`mkAsyncFifo` / `mkChanAsyncCdc` / `mkBusAsyncBridge`），且先于 `XR-SCHED-003` 执行以避免异步边插入冗余同步切点 | 根治亚稳态与跨时钟组合环，并保证零冗余延迟开销 |
| `XR-RDC-001` | 跨复位域收敛信号必须经同步释放复位桥或显式隔离门控 | 根治复位异步撤离造成的亚稳态传播 |
| `XR-PWR-001` | 可关断电源域断电前必须先拉高隔离钳位（`isoEn`）并保存保持状态；跨标称电压域通信必须插入电平转换器 | 根治断电域不定态 `X` 传播与跨压过应力 |
| `XR-FAB-001` | 异构互连边经 `mkWidthConv` / `mkBurstSplit` / `mkRobTracker` / `mkBusAsyncBridge` 适配后，数据宽、突发长度与 ID 范围须严格落入从设备原生受理域 | 根治静默截断与事务 ID 混叠 |
| `XR-SERDES-001` | `B11 PhyLinkABI` 串行链路实现须通过 5 套无界 `mode prove`（`8b/10b` 双射、`64b/66b` 与 `128b/130b` 自同步加解扰、变速箱无损、`SKP` 弹性缓冲与多通道去偏斜）及变异杀伤 | 确保高速串行 PCS 数学级正确 |
| `XR-DFI-001` | 并行存储 `DfiIfc` 与训练状态机须通过换向保护拍（`tWTR`/`tRTW`）与数据切片无冲突无界证明 | 解耦 `DDRC`/`LPDDR4` 控制器与物理 `DDR PHY` |
| `XR-VER-002` | 流片签核级芯片须补齐 `SPEF -> SDF`（`min`/`typ`/`max`）寄生反标门级时序后仿与静态压降检查 | 补足静态 STA 之外的跨异步域毛刺与压降盲区 |

---

## `B11 PhyLinkABI` 与跨界新增契约

- **串行与并行物理链路（`SerdesAbi.bs` + `DfiAbi.bsv`）**：泛化状态类型类 `LineCodec c st dw sw | c -> st dw sw` 支持零宽至 58 位编码状态；上腰标准切面收敛为 `PipeLaneIfc`/`PipeGroupIfc`、`MiiPcsIfc`、`DPhyPpiIfc`、`RdiPhyIfc` 与并行存储 `DfiIfc#(ratio, slices)`。
- **调试与在线密钥流插座（`SocketAbi.bsv` + `CipherAbi.bs`）**：`DmiIfc#(aw)` 将 RISC-V Debug `DTM` 与多核 `DM` 沿标准总线正交拆分；`CipherKeystreamIfc#(kw, bw)` 供 `ipmem/opi` 等存储控制器在装配期热替换透明加密密钥流引擎，避免 `L4 -> L4` 同层互赖。

