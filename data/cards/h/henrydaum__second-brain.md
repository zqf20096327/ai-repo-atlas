# henrydaum/second-brain

⭐ 696 · Python · 推送 2026-12-18 · [GitHub](https://github.com/henrydaum/second-brain) · 个人维护

**自托管插件化 AI agent 框架，接入 LLM 执行多模态任务**

一个自托管的 AI agent 框架，自称 'AI agents 的操作系统'：核心是一个小型 kernel，负责插件契约、插件运行的沙箱、安全策略与插件装卸，其余能力全部以插件形式提供。通过 venv 安装源码后运行 main.py 启动终端前端或 headless 模式，并提供 Web 界面（localhost:8765）进行对话；使用前需在 Models 页面添加模型。开发文档包括 KERNEL.md、SDK.md 与 POLICY.md，数据（设置、已装插件、工作区、日志）存放在系统用户数据目录之外部路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- kernel+插件架构：插件契约、沙箱 boxes、安全策略与装卸机制
- 提供插件 SDK 与示例模板（docs/SDK.md、templates/）
- 终端 REPL 与 Web 界面（localhost:8765）两种前端
- README 明示需先在 Models 页面添加模型才能使用

## 适用场景

- 自托管一个可扩展插件的 AI agent 运行环境
- 为 agent 编写自定义插件并遵循安全策略
- 在终端或浏览器中通过消息平台多模态交互完成任务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: A self-hosted AI agent built on a small *kernel* (the plugin contract, the SDK,
> L26:  kernel/ the kernel; plugins import only its front door (from kernel import Plugin, capability)

## 星数曲线

```mermaid
xychart-beta
    title "henrydaum/second-brain 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 685 --> 697
    line [686, 687, 688, 689, 690, 691, 692, 693, 692, 691, 693, 694, 695, 696, 696]
```

2026-11-20 686 → 2026-12-19 696（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `bae277f1e080` · [字段定义](../../DATASET.md)*
