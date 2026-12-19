# the-open-agent/openagent

⭐ 5,790 · Go · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/the-open-agent/openagent) · [官网](https://openagentai.org) · 组织维护

**自托管个人 AI 助手平台：LLM+RAG+Agent 循环一体化**

单二进制分发的自托管个人 AI 助手平台：可接入 30+ 模型供应商并按会话切换，从上传文档构建 RAG 知识库（分块、嵌入、隔离存储），Agent 循环支持浏览器操控、Shell 执行、Office 文件读写与 MCP 工具接入。附带 BPMN 风格可视化工作流编辑器、任务调度、按供应商/模型/用户的用量与成本统计、OIDC/LDAP 单点登录与多租户。Linux/macOS/Windows 提供 x86_64/arm64 预编译二进制，监听 14000 端口；源码构建需 Go 1.25+ 与 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 30+ 模型供应商，按会话切换无需改代码
- Agent 循环：browser-use、shell 执行、Office 自动化、MCP 工具接入
- 文档摄取与语义检索的 RAG 知识库，支持隔离存储与可插拔嵌入
- BPMN 式可视化工作流 + 按供应商/模型/用户的用量成本统计

## 适用场景

- 自托管一个可联网、可操作电脑的个人 AI 助手
- 把团队文档建成知识库做检索增强问答
- 用可视化工作流编排多步骤定时任务
- 集中管理多用户/多租户的模型用量与成本

## 场景标签

`AI 助手` `聊天机器人` `RAG` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: OpenAgent is an open-source personal AI assistant that brings together powerful LLMs, your own knowledge base, and 
> L77: `OpenAI` · `Azure OpenAI` · `Anthropic Claude` · `Google Gemini` · `DeepSeek` · `Mistral` · `Grok` · `Qwen` · `Doub

## 星数曲线

```mermaid
xychart-beta
    title "the-open-agent/openagent 星数(近 23 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 5746 --> 5796
    line [5751, 5750, 5755, 5754, 5755, 5757, 5759, 5761, 5765, 5766, 5767, 5769, 5774, 5776, 5780, 5787, 5789, 5791, 5792, 5786, 5787, 5790, 5790]
```

2026-11-20 5,751 → 2026-12-19 5,790（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `27b8d1f1a016` · [字段定义](../../DATASET.md)*
