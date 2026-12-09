# 插件与工作流 Hook 规范 v2.0

息壤通过统一注册表 `xirang_core.ext.Registry` 对外开放十一类扩展点与十四种工作流生命周期事件。内建实现与用户自定义插件共用同一套接口。

## 不可变约束

插件与工作流 Hook **不得回改已解出的配置**。工具在触发 Hook 前对已解出的旋钮取值做快照，执行后核对快照；任何篡改立即报 `XR-PLUG-004` 并终止执行。`config --why` 对旋钮来历的五问追溯不因插件或 Hook 介入而失真。

## 发现与加载途径

| 途径 | 写法或机制 | 加载顺序 |
| :--: | :--: | :--: |
| 已安装包 | `entry_points(group="xirang.plugins")` | 最先加载 |
| 工作区清单 | `workspace.yaml` 的 `plugins:` | 其次加载 |
| 包清单 | `ip.yaml` 的 `plugins:` | 再次加载 |
| 命令行 | 全局参数 `--plugin <模块名或.py路径>` | 最后加载 |

插件模块须提供 `register(registry)` 或 `xirang_plugin(registry)` 入口函数。加载失败、文件缺失或缺少入口报 `XR-PLUG-001`。

## 清单声明写法

```yaml
plugins:
  - ./plugins/custom_check.py
  - { use: my_xirang_ext.plugin, when: { mmu: true } }

hooks:
  before_build:
    - { task: pre-check, priority: 10, desc: 构建前检查 }
    - { plugin: custom_guard, when: { target: [fpga, asic] } }
```

## 十一类一等扩展点

| 扩展点 | 注册方法 | 用途 |
| :--: | :--: | :--: |
| `driver` | `register_driver` | 新增 HCL/HDL 编译驱动（支持十一类一等语言与混编图） |
| `bus` | `register_bus` | 新增总线绑定器与引脚契约 |
| `profile` | `register_profile` | 新增黑盒协议接口映射与适配器 |
| `fabric` | `register_fabric` | 新增片上互连织物实现与拓扑求解器（`xbar`/`noc`/`bridge`） |
| `socket` | `register_socket` | 新增分级核、加速器、子系统与芯粒插座适配 |
| `target` | `register_target` | 新增物理目标与 PDK/FPGA/仿真提供者（绑定 `TechABI` 与 `PriceABI`） |
| `exporter` | `register_exporter` | 新增 `ran export -f <格式>` 目标 |
| `importer` | `register_importer` | 新增外部工程或生态目录导入器 |
| `backend` | `register_backend` | 新增综合、仿真或形式化工具适配 |
| `check` | `register_check` | 新增静态、形式化或矩阵诊断检查函数 |
| `hook` | `register_hook` | 绑定生命周期事件回调 |

同名扩展点默认禁止静默覆盖，重复注册报 `XR-PLUG-002`；仅当显式传入 `override=True` 时允许替换。

## 生命周期事件

合法事件名限定为以下十四项，使用未知事件名报 `XR-PLUG-003`：

- `on_load`：清单加载与校验完成
- `on_resolve`：配置层叠求解完成
- `on_plan`：构建计划 `BuildPlan` 生成完成
- `before_gen` / `after_gen`：生成寄存器组与顶层前后
- `before_build` / `after_build`：构建与综合前后
- `before_test` / `after_test`：测试矩阵执行前后
- `before_export` / `after_export`：导出渲染前后
- `before_asic` / `after_asic`：流片展平与后端前后
- `on_diagnostic`：诊断结果路由汇总时

声明式 `hooks:` 中的 `task:` 必须指向同一份清单 `tasks:` 中已定义的任务，否则报 `XR-PLUG-003`。命令行传入 `--no-hooks` 时跳过所有 Hook 执行，且 `ran build --plan` 不再列出被禁用的 Hook。

## 工具查看与诊断

- `ran doctor --plugins`：列出已加载插件与十一类扩展点的注册明细。
- 诊断号：`XR-PLUG-001`（加载失败）、`XR-PLUG-002`（注册冲突）、`XR-PLUG-003`（事件或配置无效）、`XR-PLUG-004`（试图改写只读配置）。

## 反例判据

- 重复注册同名导出器而未声明 `override=True`：立即报 `XR-PLUG-002`。
- `hooks:` 使用 `before_deploy` 等未定义事件名，或指向不存在的 `task`：立即报 `XR-PLUG-003`。
- Hook 函数在执行期修改已解出旋钮的值：立即报 `XR-PLUG-004`。
- 传入 `--no-hooks` 后，`ran build --plan` 与实际构建均不再触发任何 Hook。
