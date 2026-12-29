# tanaikech/adk-gas

⭐ 14 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/tanaikech/adk-gas) · [官网](https://medium.com/google-cloud/agent-development-kit-for-google-apps-script-2413e97e8d84) · 个人维护

**在 Google Apps Script 环境构建 AI agent 的开发工具包**

面向 Google Apps Script 运行时的 Agent Development Kit，核心是 LlmAgent 与 Planner-Executor-Synthesizer 架构，用 DAG 阶段式编排替代递归 ReAct 循环，以适配 GAS 的 6 分钟执行上限与同步网络限制。提供 MCP 服务器接入（含官方 Google Workspace MCP）、A2A 协议通信、子代理嵌套、基于 Google Drive Markdown 文件的 Agent Skills、HITL suspend/resume 分块状态持久化与 token 配额保护。可通过 GAS 库或直接复制源码安装，需 Gemini API Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Planner-Executor-Synthesizer 架构，DAG 阶段式编排适配 GAS 6 分钟执行限制
- 支持 MCP 服务器、A2A 协议、子代理与 Google Drive 上的 Agent Skills
- HITL suspend/resume 与压缩分块状态持久化，累计 token 配额保护
- 内置 Python 代码执行、Google Search、URL Context 与 FileSearch RAG 工具

## 适用场景

- 在 Google Apps Script 中构建能调用 Sheets/Drive/Gmail 等 Workspace 能力的 agent
- 通过 MCP 与 A2A 协议将远程工具与其他代理纳入编排
- 在 6 分钟执行上限内运行带失败重规划的多步 agent 任务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: # GASADK (Agent Development Kit for Google Apps Script)
> L15: At the core of GASADK is the **LlmAgent**, powered by the **Planner-Executor-Synthesizer (PES)** architecture. It u
> L66: - **MCP Servers**: Native integration to dynamically discover (`tools/list`) and invoke tools on external servers u

## 星数曲线

```mermaid
xychart-beta
    title "tanaikech/adk-gas 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-09", "2026-12-14", "2026-12-29"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-11-30 12 → 2026-12-29 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8d2cc9f66f1a` · [字段定义](../../DATASET.md)*
