# 物理目标与解耦计价契约规范 v2.0

本文件规定 **`B1 TechABI`（物理目标契约）** 与 **`B8 PriceABI`（多目标解耦计价契约）**，将工艺厂、标准单元、SRAM 宏、焊盘、FPGA 原语与行为模型彻底剥离至独立目标包，实现「换工艺或换目标零 RTL 改动」。

---

## `B1 TechABI`：六大物理原语插座

业务 IP（`kind: ip`）与通用库（`kind: library`）通过 `requires: [tech.*]` 声明所需物理原语，由激活的 `--target` 目标包（`kind: target`）通过 `provides:` 绑定具体实现。

| 插座接口 | 语义职责 | 允许替换的提供者形态 |
| :--: | :--: | :--: |
| `TechSram` | 同步单口/双口存储阵列与字节写掩码、MBIST 旁路接口 | ICS55/Sky130/IHP130 编译宏、FPGA BRAM、行为寄存器阵列 |
| `TechPad` | 输入/输出/三态/开漏/模拟/电源焊盘单元与 `PadCtl` 电气属性绑定 | 工艺 IO 单元、FPGA IOBUF、仿真直通线 |
| `TechClk` | 毛刺无关时钟门控单元（ICG）、时钟复用器与双拍跨时钟同步器 | 工艺标准 ICG（`mkTechCg`）、FPGA BUFGCE、可综合行为模型 |
| `TechPwr` | 电源开关、电平转换（Level Shifter）、隔离单元与 UPF 电源域锚点 | 多电压标准单元、单电压直通壳层 |
| `TechPhy` | PLL、POR、SerDes PMA、温度传感与高速模拟硬核外壳 | 工艺硬核封装、FPGA MMCM/GTP、行为占位模型 |
| `TechFlow` | 综合、STA 角表、DRC/LVS/天线预设、利用率上限与签名流程元数据 | `pdkics55`、`pdksky130`、`pdkihp130`、商业 PDK、`fpgatarget`、`simbehav` |

### `XR-TECH-001` 工艺纯净门禁

除 `kind: target` 目标提供者包外，任何 `ip` 或 `library` 的 `hwsrc/` 目录**严禁直接例化具体工艺或厂商原语**（如 `ics55_`、`sky130_`、`sg13g2_`、`gf180mcu_`、`S55N*`、`SP22*`、`tc_io_*` 或固定 `XPM_*` 原语）。违例一律触发 `XR-TECH-001`（默认 `error`）。

### `XR-TECH-002` 物理链路能力门禁

需要高速收发器、差分 I/O 或硬核 `DDR PHY` 的组件，须在 `requires:` 中声明细分物理能力标签（`tech.phy.oversample`、`tech.phy.lvds_io`、`tech.phy.hard_serdes`、`tech.phy.ddr_dfi`、`tech.analog.stdcell_synth`）。若激活目标的 `provides:` 不满足所请求的 `tech.phy.*` 标签，求解器触发 **`XR-TECH-002`**（默认 `error`）并阻断流片装配。

### `XR-TECH-003` 六视图硬宏与模拟端口同构门禁

凡 `kind: macro` 或混合信号目标子包，须在 `ip.yaml` 的 `views:` 中声明 `{rtl, behav_rnm, liberty, lef, gds, spice}` 六视图，确保 `.v`、`.lib`、`.lef` 与 `.sp`（含电源地引脚 `VDD`/`VSS`）四方端口名、位宽与方向完全一致；`AnalogAbi.bsv` 以 `PowerRail#(mv)`、`AnalogNet` 与 `DiffAnalog` 静态隔离不同标称电压轨。

### `XR-PAD-001` 与 `XR-DFT-001` 硅片边界门禁

- **`XR-PAD-001`**：声明式四边 `Padring` 须校核各 IO Bank 电源/地焊盘对大电流推挽输出引脚的同时开关噪声（SSO）最小配比，并装配 `Corner`、`Filler`、`PowerCut` 与 `SealRing`。
- **`XR-DFT-001`**：受测顶层须支持可测性旁路（`scan_mode`/`scan_en`/`rst_bypass`/`mbist_en`），生成扫描链/ATPG（目标固定型故障覆盖率 `>= 95%`）与 March C- `mkSramMbist` 接入点。

---

## 标准物理目标提供者清单

| 目标包名 | 定位 | 典型承载内容 |
| :--: | :--: | :--: |
| `pdkics55` | 当前主用 ASIC 工艺目标 | ICS55 工艺宏、ECOS SRAM/IO 宏封装、`ecc syn_sta/rtl2gds` Presets |
| `pdksky130` | SkyWater 130nm 开源 ASIC 目标 | Sky130 SRAM/IO/ICG 映射与 OpenROAD 后端参数 |
| `pdkihp130` | IHP SG13G2 130nm 开源 ASIC 目标 | IHP130 宏与数字流程预设 |
| `fpgatarget` | FPGA 原语目标 | BRAM/URAM、BUFGCE、MMCM 与 IOBUF 抽象实现 |
| `simbehav` | 纯行为仿真与形式化目标 | 零工艺依赖可综合模型与 SymbiYosys 抽象假设 |

目标提供者包在 `ip.yaml` 中声明 `kind: target` 与 `provides:`：

```yaml
name: pdkics55
version: 0.1.0
spec: "2.0"
kind: target
provides:
  - tech.sram
  - tech.pad
  - tech.clk
  - tech.pwr
  - tech.phy
  - tech.flow
```

---

## `B8 PriceABI`：目标解耦多维度计价契约

### 责任分离

- **IP 包侧（`ip.yaml`）**：仅可声明**工艺无关**的结构成本基向量（`cost_basis:`）以及不影响面积的旋钮豁免列表（`test.noarea:`），严禁把某一特定 PDK 的测量常数硬编码进功能分支摘要循环之外的耦合结构。
- **目标标定侧（`price/<target>.yaml`）**：每个物理目标拥有独立的标定文档（默认回退读取历史兼容的 `ip.yaml` 内嵌 `area:`），分别服务于 `--target pdkics55`、`--target fpgatarget` 等场景。

### ASIC 与 FPGA 共用代数引擎

| 目标口径 | 主要度量字段 | 插值与外推约束 |
| :--: | :--: | :--: |
| ASIC 工艺（如 `pdkics55`、`pdksky130`） | `um2`、`fmax_mhz`、`pw_mw` | `error.sign: over`、`margin` 由残差定、增量尾巴出格取全曲线最大值 |
| FPGA 器件（如 `fpgatarget`） | `lut`、`ff`、`bram`、`dsp` | 共用同一分段线性插值与上界提升代数 |

### 四项强制校验与交叉证伪

1. **留一法交叉证伪（`XR-PRICE-001`）**：对 `measured` 表中每组已填全旋钮的实测点，拿「基线 + 参数增量 + 特性叠加」模型乘以 `1 + margin` 预测，若任意一点出现**预测低于实测**且 `error.sign: over`，立即报错并计算所需最小 `margin`。
2. **平坦曲线门禁（`XR-AREA-002`）**：基线参数沿多个格点量测极差比 $\frac{\max - \min}{\max} < 0.5\%$ 时，判定该旋钮未进入硬件数据通路并告警/报错。
3. **增量默认值归零**：`area.params.<name>` 在旋钮默认值处必须严格等于 `0`，防止基线面积被重复叠加。
4. **未实测特性审计（`XR-AREA-005`）**：一旦包内存在 `measured` 表，凡声明了价目表的特性至少须有一行将其设为开启状态的实测点。
