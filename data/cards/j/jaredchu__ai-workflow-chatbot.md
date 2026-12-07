# jaredchu/ai-workflow-chatbot

⭐ 3 · JavaScript · 推送 2026-12-06 · [GitHub](https://github.com/jaredchu/ai-workflow-chatbot) · [官网](https://lanterncove.jaredchu.com/) · 个人维护

**在 Cloudflare Workers 上部署基于自有内容的 RAG 店面聊天机器人**

以单个 Cloudflare Worker 运行的 RAG 聊天机器人起步模板：通过 Cloudflare AI Search 检索自有产品与政策页面，生成带引用链接的回答；Durable Object 管理会话并按 TTL 删除。默认生成模型为 DeepSeek V4.1 Flash，可配置切换到 OpenAI Chat Completions。本地模式使用内置目录与确定性 mock 回复，无需凭据即可运行；附虚构渔具商店示例站与四技能工作流指南。内置访问码/Turnstile 验证、IP 限速与每日付费轮次预算机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Worker 部署：AI Search 检索 + Durable Object 会话 + 生成模型
- 回答附引用链接，独立模型调用校验引用与摘录一致
- 本地 mock 模式无需凭据，提供重试失败注入测试变量
- 支持 upload-only 自定义 Markdown 索引与回退实例切换

## 适用场景

- 为电商店面搭建引用自有产品与政策页面的客服聊天机器人
- 把站点 sitemap 自动爬取内容接入 RAG 问答
- 在无凭据本地环境中开发调试 RAG 流程
- 将模板适配到其他领域的文档问答

## 场景标签

`聊天机器人` `文档问答` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L5: Cloudflare Worker with AI Search, Durable Object conversations, and OpenAI
> L6: or DeepSeek for generation.
> L68: 4. The live storefront model writes a conversational reply and selects up to

## 星数曲线

```mermaid
xychart-beta
    title "jaredchu/ai-workflow-chatbot 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `864f9be9fb68` · [字段定义](../../DATASET.md)*
