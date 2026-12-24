# ueberdosis/ai-toolkit-demos

⭐ 26 · TypeScript · 推送 2026-12-23 · [GitHub](https://github.com/ueberdosis/ai-toolkit-demos) · [官网](https://tiptap.dev/docs/content-ai/capabilities/ai-toolkit/overview) · 组织维护

**Tiptap AI Toolkit 的 Next.js 演示合集，面向开发者**

基于 React + Next.js 的示例项目，展示 Tiptap AI Toolkit 的各类用法：AI Agent 聊天机器人（读取/编辑文档）、变更审阅（建议式接受/拒绝）、多文档操作、评论线程管理、schema 与选区感知，以及插入内容、校对、通用编辑等单一任务的 Workflow；另含服务端 AI Toolkit 示例（协作文档编辑、流式工具调用）。运行需配置 Tiptap Pro 扩展的 .npmrc、OpenAI/Anthropic API key，服务端示例还需 Tiptap Cloud 密钥；可选 Upstash Redis 做限流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多类 AI Agent 示例：文档读写、多文档、评论线程、schema/选区感知
- 变更审阅示例支持逐条/批量接受或拒绝 AI 修改建议
- 服务端 AI Toolkit 示例支持流式 tiptapEdit 工具调用与 tracked-changes 模式
- 基于 Vercel AI SDK 的流式响应

## 适用场景

- 为 Tiptap 编辑器接入 AI 文档编辑功能前先跑通示例
- 参考 AI 建议审阅（accept/reject）交互的实现方式
- 搭建服务端执行的 AI 文档编辑流程

## 场景标签

`聊天机器人` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L3: This is a Next.js project demonstrating the Tiptap AI Toolkit capabilities.
> L44: - AI SDK by Vercel
> L46: - Tiptap AI Toolkit

## 星数曲线

```mermaid
xychart-beta
    title "ueberdosis/ai-toolkit-demos 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-10", "2026-12-24"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-25 25 → 2026-12-24 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `985e8b060892` · [字段定义](../../DATASET.md)*
