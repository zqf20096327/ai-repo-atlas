# Thanatos9404/llmslim

⭐ 32 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Thanatos9404/llmslim) · [官网](https://www.llmslim.app) · 个人维护

**无需 LLM 调用的 AI agent 长期记忆与上下文压缩库（MCP 服务器）**

LLMSlim 逐字存储用户与 agent 的消息到本地 SQLite（可选 Postgres/MongoDB），检索时用确定性排序代码在设定 token 预算内返回回答问题的片段，存储与召回均不做模型调用、无需 API key。以 MCP 服务器、Python 库和 HTTP 服务器三种形式提供，提供 remember/recall/forget 等五个 MCP 工具，附带 extractive 式提示压缩与上下文规划器。默认词法匹配对换措辞的提问可能漏召回；语义模式需额外安装。仓库本体为 MIT 的 Core 版本，Orbit（托管）与 Vault（自托管 VPC）为专有的独立产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 存储与召回均为纯代码，无 LLM/embedding 调用与 API key，结果确定性可复现
- 以 MCP 服务器接入 Claude Code、Codex、Gemini CLI 等编码工具
- fit_context 可将长日志/文档压缩到指定 token 预算
- 用户与 agent id 在服务器启动时固定，防止注入文本跨用户读写记忆

## 适用场景

- 给 coding agent 加跨会话长期记忆
- 把长对话历史压缩到模型的 token 预算内以控制成本
- 在本地预处理 RAG 检索文档、敏感内容不出本机

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Long-term memory and context selection for AI agents and coding tools, with no LLM call.**
> L91: - **Makes no LLM call.** By default, storing and recalling are plain code: no model, no embedding API, no API key.

## 星数曲线

```mermaid
xychart-beta
    title "Thanatos9404/llmslim 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 26 --> 33
    line [27, 28, 32, 32]
```

2026-12-04 27 → 2027-01-02 32（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `13b77a4f13eb` · [字段定义](../../DATASET.md)*
