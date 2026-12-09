# 成熟度规范 v2.0

每个包在 `ip.yaml` 的 `identity.maturity` 声明一档，并在 README 挂对应徽标。

**仓库存在与否不由某一种工艺决定。** 同一份源码在 `TechABI` 保护下跨 PDK/FPGA/仿真演进，用等级如实表达它到了哪一步。

---

## 五档成熟度与升级门禁

| 档 | 徽标色 | 判据 |
| :--: | :--: | :-- |
| `planned` | 灰 | 有 `ip.yaml` 与契约签名，无实现 |
| `simulated` | 黄 | 多语言编译/类型检查过 · 满足 `XR-SCHED-001..003` 无调度环 · 行为/一致性仿真与形式化 BMC+变异必杀回归全绿 |
| `fpga-proven` | 橙 | 上板跑通（绑定 `fpgatarget`），有可复现比特流与外设/OS 测试记录 |
| `asic-ready` | 绿 | `TechABI` 目标综合签核通过，实测面积与时序写入对应 `price/<target>.yaml` 并通过留一法证伪 |
| `silicon-proven` | 亮绿 | 硅回来点亮，有实测记录 |

**升档要有证据。** 证据（综合日志、面积基线、波形、上板记录）**另开分支存放**，不进主分支——克隆主分支的人不必拖几百兆的证据文件，而证据确实留着、可追溯。主分支 README 用相对路径 `../../tree/<分支>` 把这些分支指出来。

---

## 二、与 ECOS 目录词汇的映射

ECOS Factory 的 IP 目录用另一套五档。两边不同名，工具需要存映射，否则将来提交要手工翻译。

| 我们 | ECOS | 说明 |
|:--|:--|:--|
| `planned` | `In development` | 立项，无实现或实现未完 |
| `simulated` | `Prototype` | 有实现，仿真过 |
| `fpga-proven` | `In evaluation` | 有硬件证据但未签核 |
| `asic-ready` | `In verification` | 后端流程走通 |
| `silicon-proven` | `Silicon-proven` | 同名同义 |

**注意 ECOS 目录的准入门槛是 silicon-proven。** 所以对齐它们的元数据是为了**将来能进**，不是现在就能进。

---

## 规格溯源与徽标写法

- 主分支 `main` 只承载工程使用与接口文档；原始手册、规范全文、核对表与外部材料摘要统一隔离存放在孤儿 `spec` 分支。
- 徽标写法：

```markdown
![maturity](https://img.shields.io/badge/maturity-planned-lightgrey)
![license](https://img.shields.io/badge/license-MulanPSL--2.0-blue)
```

颜色：`planned` 灰 · `simulated` 黄 · `fpga-proven` 橙 · `asic-ready` 绿 · `silicon-proven` 亮绿。
