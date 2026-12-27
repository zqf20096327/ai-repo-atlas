# the-open-agent/openagent

⭐ 5,800 · Go · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/the-open-agent/openagent) · [官网](https://openagentai.org) · 组织维护

**自托管个人 AI 助手平台：集成 LLM、RAG 知识库与 agent 循环**

开源、可自托管的个人 AI 助手平台，将 LLM 接入、个人知识库与自主 agent 循环合并于一个平台。用户可连接任意模型提供商并按会话切换，从文档构建 RAG 知识库，并让 agent 执行浏览器操作、shell 命令、Office 文件读写及 MCP 兼容工具调用。以单个二进制文件分发（Linux/macOS/Windows，x86_64/arm64），无需运行时依赖，也可通过 Docker 或源码构建；平台层提供 SSO、多租户、审计日志、用量分析与可视化工作流编辑器。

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

- 接入 30+ 模型提供商，按会话切换无需改代码
- 文档摄取自动分块、嵌入并索引，支持隔离知识库
- Agent 循环支持 browser-use、shell 执行、Office 自动化与 MCP 工具
- BPMN 风格可视化工作流编辑器与任务调度

## 适用场景

- 搭建自己的知识库问答助手
- 让 agent 自动完成网页浏览与信息搜集
- 用可视化工作流编排多步骤自动化任务
- 自托管环境统一管理多个 LLM 的用量与成本

## 场景标签

`AI 助手` `RAG` `文档问答` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: OpenAgent is an open-source personal AI assistant that brings together powerful LLMs, your own knowledge base, and 
> L76: `OpenAI` · `Azure OpenAI` · `Anthropic Claude` · `Google Gemini` · `DeepSeek` · `Mistral` · `Grok` · `Qwen` · `Doub
> L111: |**Single Binary**|One executable file — no installer, no runtime dependencies. Download and run instantly on any 

## 星数曲线

```mermaid
xychart-beta
    title "the-open-agent/openagent 星数(近 25 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 5751 --> 5804
    line [5755, 5757, 5759, 5761, 5765, 5766, 5767, 5769, 5774, 5776, 5780, 5787, 5789, 5791, 5792, 5786, 5787, 5790, 5792, 5793, 5795, 5797, 5799, 5800, 5800]
```

2026-11-28 5,755 → 2026-12-27 5,800（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `aa14bcb5b301` · [字段定义](../../DATASET.md)*
