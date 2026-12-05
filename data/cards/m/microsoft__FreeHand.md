# microsoft/FreeHand

⭐ 1,701 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/microsoft/FreeHand) · [官网](https://microsoft.github.io/FreeHand/) · 组织维护 · 中文 README

**极简 agent harness：约200词提示+单个bash工具跑前沿模型**

Microsoft Research AgentOpt 系列中的终端 coding agent harness：给模型约200词的纯描述性运行时提示、一个 bash 工具和自管理上下文的权限，由模型自行决定策略、工具构造、命令超时与上下文保留；内置计量器显示上下文、token、成本与耗时。提供终端、浏览器（freehand web）与桌面应用三种界面，支持会话恢复、撤销与模型切换。README 明确标注 Alpha 阶段且无沙箱，命令以用户权限直接执行；弱模型下 README 自述表现不如传统 harness。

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

- 约0.35K token 的模型侧界面与单个 bash 工具，模型自管上下文与命令超时
- 计量器实时显示上下文大小、token（含缓存占比）、成本与耗时
- 终端/浏览器/桌面三种界面，流式 Markdown、会话恢复与 per-turn 撤销
- 支持 OpenAI、Anthropic、GitHub Copilot 及任意 OpenAI 兼容 API 与 LiteLLM 网关

## 适用场景

- 在终端里让前沿模型直接完成修测试、改代码等任务
- 以更低成本对比评测不同 harness 的基准表现
- 需要无预设工具集、由模型自主决策的 agent 运行环境
- 通过桌面应用或浏览器界面查看文件、Git 变更并继续会话

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L15: **An agent harness that leaves the decisions to the model.**
> L17: Freehand gives a frontier model a runtime description of about 200 words, one `bash` tool, and control over its own
> L173: |Any OpenAI-compatible Chat Completions API|`freehand --provider openai-chat --api-base <url> --api-key-env <VAR>`

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FreeHand 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 875 --> 1776
    line [950, 1701]
```

2026-12-04 950 → 2026-12-05 1,701（+751）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `477be693c4bd` · [字段定义](../../DATASET.md)*
