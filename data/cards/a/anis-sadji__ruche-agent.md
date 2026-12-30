# anis-sadji/ruche-agent

⭐ 6 · TypeScript · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/anis-sadji/ruche-agent) · 个人维护 · 中文 README

**本地优先的多智能体桌面助手，支持云 API 与本地 GGUF 模型**

Ruche Agent 是一个本地优先的桌面多智能体助手，主打隐私与本地控制：搭配本地模型时数据不出本机。由主智能体调度 16 个专职子智能体（办公文档、代码、桌面控制、邮件日历、浏览器自动化、数据库、RAG 等），多数子智能体在后台独立循环运行并仅回传结果。编排引擎针对紧凑模型做优化：紧凑工具声明、按需加载工具组、本地语义过滤（bge-m3）、上下文压缩与待办清单驱动的执行循环。需 Node.js 20+，完整安装约 5 GB；其中 11 个智能体作者标注为尚未充分实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 16 个专职子智能体，各自隔离上下文后台运行
- 聊天输入框内置矢量绘图板，支持 SVG 导出
- 通过 node-llama-cpp 直接在 Node.js 加载 .gguf 模型，无需外部服务器
- 紧凑工具声明与按需加载，适配小参数模型

## 适用场景

- 在本地离线运行一个能操作文件与桌面任务的 AI 助手
- 让子智能体分工处理办公文档、网页抓取、深度研究等多步任务
- 用本地模型做私密的数据分析与知识库检索

## 场景标签

`AI 助手` `多智能体` `RAG` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Autonomous, local-first multi-agent desktop assistant
> L11: - **Cloud APIs**: Anthropic (Claude), OpenAI, Google Gemini, Groq, DeepSeek, Mistral, OpenRouter, Together, xAI, Fi
> L44: Each specialized agent has its own clear role. The main agent simply picks the one that matches your request (or ch


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `82b9adcc980c` · [字段定义](../../DATASET.md)*
