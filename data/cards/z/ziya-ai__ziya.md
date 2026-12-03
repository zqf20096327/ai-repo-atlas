# ziya-ai/ziya

⭐ 42 · Python · MIT · 推送 2026-11-18 · [GitHub](https://github.com/ziya-ai/ziya) · [官网](https://github.com/ziya-ai/ziya) · 个人维护

**自托管本地 AI 工作台：聊天 UI 与编码代理合一**

一个在本地运行的 Python 工具，把聊天界面与编码代理合并：读取磁盘上的项目、提出可点击应用/撤销的 diff、运行 shell 工具、内联渲染图表与数学公式。支持多线程并行、线程持久化与 fork 续接、后台任务、终端 shadow 包装、大文件（如 10,000 页 PDF）入上下文。接入 Bedrock/Anthropic/OpenAI/Gemini/z.ai 及 Ollama/LM Studio 本地模型，可在会话中途切换模型；工具结果带签名以拒绝伪造输出。MIT 许可，无账号与遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多会话并行与持久化：线程 fork、续接，模型被告知离开期间的项目变化
- diff 提出→点击应用→可撤销的代码修改流程
- PDF/Word/Excel/图像/抓包文件直接入上下文，支持超大 PDF
- 工具结果密码学签名，伪造的工具输出被拒绝

## 适用场景

- 在本地对仓库提出修改并审阅应用 diff
- 同时推进多个调查/迁移/设计任务而不丢上下文
- 通过本地模型（Ollama/LM Studio）在无云账号下使用编码代理
- 阅读大型 PDF、抓包等材料并结合代码提问

## 场景标签

`编码 Agent` `代码审查` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L1: A self-hosted AI harness for technical work — the chat UI and the coding agent in one local tool.
> L16: - **Use any model, and switch mid-thread.** Bedrock, Anthropic, OpenAI, Gemini, z.ai, or a local model through Olla
> L19: `pip install ziya`, then run `ziya` in your project and open `localhost:6969`. Quick start · Coming from another to

## 星数曲线

```mermaid
xychart-beta
    title "ziya-ai/ziya 星数(近 3 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-12-03"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-10-31 41 → 2026-12-03 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `a7aebe265ad1` · [字段定义](../../DATASET.md)*
