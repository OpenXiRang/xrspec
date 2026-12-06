# 契约规范 v0.3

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
- **`PadCtl#(n)`**：工艺无关焊盘控制接口（`ie`、`oe`、`od`、`pu`、`pd`、`schmitt`、`ds`、`analog`），对齐 `pinmux` 与 `pdk` 焊盘单元，不泄漏工艺原语名进叶子 IP。

