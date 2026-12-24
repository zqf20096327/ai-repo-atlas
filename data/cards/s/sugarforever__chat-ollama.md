# sugarforever/chat-ollama

⭐ 3,538 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/sugarforever/chat-ollama) · 组织维护

**自托管 Agent 应用：连接本地与托管模型运行持久化 AI Agent**

基于 Pi Durable 与 SvelteKit 构建的开源 Agent 应用，提供网页界面运行 AI Agent：支持多模型对话并可在会话中切换模型，会话状态持久化、关闭浏览器后任务继续运行；支持上传 PDF/Markdown/纯文本建知识库并带来源引用提问；内置文件与 shell 工具，可通过 MCP 接入本地和远程工具，支持可复用技能安装。数据存于本地 SQLite 与文件，无需独立数据库或向量服务；应用无登录机制，示例绑定本机运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 OpenAI 兼容端点接入 Ollama 等本地模型与托管服务，会话内切换模型
- 上传 PDF/Markdown/纯文本构建知识库，问答带来源引用
- 持久化会话与任务：关闭浏览器后任务继续运行
- 内置文件/shell 工具并支持 MCP 接入本地与远程工具

## 适用场景

- 自托管一个可切换本地与云端模型的 Agent 聊天界面
- 上传文档建知识库，带引用来源提问
- 通过 MCP 给 Agent 接入自定义工具与技能

## 场景标签

`RAG` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: ChatOllama is an open source agentic app for running AI agents across local and
> L11: - **Chat with your choice of model:** connect AI providers or local models through
> L15: - **Document knowledge bases:** upload PDF, Markdown, and plain-text documents,

## 星数曲线

```mermaid
xychart-beta
    title "sugarforever/chat-ollama 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 3526 --> 3538
    line [3527, 3528, 3530, 3531, 3530, 3529, 3530, 3531, 3532, 3534, 3535, 3534, 3535, 3536, 3537, 3536, 3535, 3536, 3537, 3537]
```

2026-11-25 3,527 → 2026-12-24 3,537（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a66b77bc79b4` · [字段定义](../../DATASET.md)*
