# symfony/ai-demo

⭐ 48 · PHP · MIT · 推送 2026-12-26 · [GitHub](https://github.com/symfony/ai-demo) · [官网](https://symfony.com/packages/ai-demo) · 组织维护

**演示 Symfony AI 组件功能的 Symfony 示例应用**

symfony 官方维护的 Symfony AI 组件演示应用：以 Symfony 8.2 + Twig LiveComponent 构建，包含 11 个用例，覆盖 RAG 问答（Symfony 博客、Wikipedia、YouTube、OCR 文档）、结构化输出、图像编辑、语音助手与多 Agent/MCP 等分组。后端依赖 PostgreSQL+pgvector 存储嵌入，通过 Messenger worker 与 Mercure hub 推送流式进度，支持 SSE 与 Turbo Streams 两种推送方式；内置 MCP server（current-time 工具与 Movies MCP App），并提供 e2e 测试套件与 AI Mate 开发 CLI。需 OpenAI API Key 才能运行主要功能。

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

- 11 个用例覆盖 RAG、结构化输出、多模态视觉、多 Agent 与 MCP 四组演示
- 通过 Messenger + Mercure 将 agent 每一步工具调用与生成过程流式推送至浏览器
- 内置 MCP server，暴露 current-time 工具与 Movies MCP App 交互界面
- AI Mate CLI 向编码 agent 提供 Symfony 项目知识并支持自定义 MateTool

## 适用场景

- 学习 Symfony AI 组件各功能的实际用法
- 参考 RAG 与向量存储在 Symfony 应用中的搭建方式
- 测试与调试 MCP server 及 MCP App 的集成
- 为 Symfony 项目配置编码 agent 助手工具

## 场景标签

`多智能体` `语音 Agent` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: Symfony application demoing Symfony AI components.
> L160:  * **Knowledge & Context** - one agent answering from the sources you switch on: the Symfony blog (RAG),
> L166:  * **Multi-Agent & MCP** - a chat drawing its tools from remote MCP servers, and a voice assistant that delegates 

## 星数曲线

```mermaid
xychart-beta
    title "symfony/ai-demo 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-11-28 48 → 2026-12-27 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `8a854bb59b31` · [字段定义](../../DATASET.md)*
