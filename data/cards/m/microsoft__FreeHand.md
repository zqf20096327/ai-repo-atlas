# microsoft/FreeHand

⭐ 14,637 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/microsoft/FreeHand) · [官网](https://microsoft.github.io/FreeHand/) · 组织维护

**面向 frontier 模型的极简 agent harness：一个 bash 工具加自管上下文**

Microsoft 出品的编码 agent 运行框架（AgentOpt 系列之一）：只给模型约 200 词的描述性提示、一个 bash 工具、模型自管理的上下文，以及显示上下文/成本/耗时的仪表，其余决策交给模型。提供终端 CLI、浏览器界面（freehand web）、桌面应用（beta）与 ACP v1 接口，支持流式 Markdown、会话恢复、逐回合撤销和模型切换。README 明确其面向 frontier 模型，较弱模型下传统 harness 表现更好；无沙箱，命令以用户权限直接运行。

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

- 单 bash 工具 + 约 200 词描述性提示，模型自定命令超时并自管上下文
- 终端/浏览器/桌面三端界面，会话共享与恢复，支持 HTML 导出
- 内置仪表显示上下文大小、token（含缓存占比）、成本与耗时
- 支持 OpenAI/Anthropic/Bedrock/Azure/Vertex 及任意 OpenAI 兼容 API 与 LiteLLM 网关

## 适用场景

- 在终端或桌面里用 frontier 模型执行修复测试、改代码等编码任务
- 用 freehand -p 做非交互式自动化任务
- 在五个基准上以 headless 运行时做 agent 评测
- 通过 LiteLLM 等网关用一个 key 接入多家模型

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L18: **An agent harness that leaves the decisions to the model.**
> L20: Freehand gives a frontier model a runtime description of about 200 words, one `bash` tool, and control over its own
> L223: |Any OpenAI-compatible Chat Completions API|`freehand --provider openai-chat --api-base <url> --model <id> --api-k

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FreeHand 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 16005
    line [950, 1701, 2458, 3388, 6184, 9395, 9981, 10611, 11043, 11446, 12057, 12386, 12948, 13332, 13619, 13823, 14047, 14195, 14379, 14527, 14637]
```

2026-12-04 950 → 2026-12-26 14,637（+13,687）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d3e2f9bb2a0a` · [字段定义](../../DATASET.md)*
