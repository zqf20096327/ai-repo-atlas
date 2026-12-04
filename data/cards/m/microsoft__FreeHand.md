# microsoft/FreeHand

⭐ 950 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/microsoft/FreeHand) · [官网](https://microsoft.github.io/FreeHand/) · 组织维护 · 中文 README

**面向前沿模型的极简终端编码 agent harness：一个 bash 工具+自管上下文**

微软研究院 AgentOpt 系列中的 agent harness：只给模型约 200 词的描述性 prompt、一个 bash 工具和一个显示上下文/token/成本/时间的计量表，由模型自行决定策略、工具与上下文管理（自动压缩默认关闭）。提供终端、浏览器（freehand web）与桌面应用（beta，未签名安装包）三种界面，支持流式 Markdown、会话恢复、per-turn undo、模型切换与 HTML 导出。支持 macOS 与 Linux（WSL2 可用），原生 Windows 尚未支持；README 明确无沙箱、无审批提示，建议在容器/VM 中运行不可信代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单个 bash 工具替代预设计工具套件，模型自建所需工具
- 模型在运行时自行修剪上下文历史（自动压缩可选项默认关闭）
- 每轮展示计量表：上下文大小、缓存 token、成本与耗时
- 终端、浏览器与桌面应用共享会话与设置

## 适用场景

- 在终端中用前沿模型完成修测试、改代码等编码任务
- 通过 freehand web 在浏览器中继续同一会话
- 桌面应用中并排查看文件、变更、Git 与终端
- 用 LiteLLM 等网关以一个 key 接入多家模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: **An agent harness that leaves the decisions to the model.**
> L29: Freehand gives a frontier model a runtime description of about 200 words, one `bash` tool, and control over its own
> L219: Freehand is part of the **AgentOpt** series from Microsoft Research. Each project tackles one part of an agent sys


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `cd0c8965e75e` · [字段定义](../../DATASET.md)*
