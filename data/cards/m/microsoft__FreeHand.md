# microsoft/FreeHand

⭐ 3,388 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/microsoft/FreeHand) · [官网](https://microsoft.github.io/FreeHand/) · 组织维护

**把决策交给模型的极简编码 agent harness（CLI/桌面/Web）**

Microsoft Research AgentOpt 系列中的 agent harness：给模型约 200 词的描述性运行时提示、单一 bash 工具、可自行编辑的上下文，以及上下文/成本/时间仪表；命令超时与上下文保留由模型自行决定，自动压缩默认关闭。提供终端、浏览器（freehand web）与桌面应用（beta）三种界面，经 ACP v1 供编辑器接入。支持 macOS 与 Linux（含 WSL2），原生 Windows 尚未发布；桌面安装包未签名。README 明确无沙箱与审批提示，建议容器/VM 运行不受信代码；作者声明其设计面向 frontier 模型，弱模型下传统 harness 仍更好。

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

- 约 200 词提示 + 单一 bash 工具 + 模型自管上下文的设计
- 模型可见仪表：上下文大小、token（含缓存）、成本与耗时
- 终端/浏览器/桌面（beta）三种界面，支持流式 Markdown、恢复会话、逐轮撤销、HTML 导出
- 支持 OpenAI、Anthropic、Bedrock、Azure、Vertex AI 及任意 OpenAI 兼容 API 与 LiteLLM 网关

## 适用场景

- 在终端中让 frontier 模型直接修复失败测试等编码任务
- 用无头模式（freehand -p）把 agent 嵌入脚本流水线
- 在浏览器或桌面应用中管理文件、Git 与会话
- 需要按 API key/网关切换多个模型供应商的本地 agent 工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: **An agent harness that leaves the decisions to the model.**
> L19: Freehand gives a frontier model a runtime description of about 200 words, one `bash` tool, and control over its own
> L179: |Any OpenAI-compatible Chat Completions API|`freehand --provider openai-chat --api-base <url> --api-key-env <VAR>`

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FreeHand 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 707 --> 3631
    line [950, 1701, 2458, 3388, 3388]
```

2026-12-04 950 → 2026-12-08 3,388（+2,438）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b731166f39aa` · [字段定义](../../DATASET.md)*
