# besidka/besidka

⭐ 32 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/besidka/besidka) · [官网](https://besidka.com) · 组织维护

**BYOK 自托管 AI 聊天应用：用自己的 API key 接入多家 LLM**

开源的 BYOK（自带密钥）AI 聊天应用，用户在提供商控制台创建 API key 后接入 Anthropic、Google、OpenAI、xAI、DeepSeek、Moonshot AI、Qwen 等模型，按用量付费并显示每条消息的价格，无订阅。功能覆盖多模型切换、推理模式、联网搜索（Brave/Exa）、深度研究报告、语音对话、图像生成、Mermaid 图渲染、项目组织、文件附件、聊天分支与公开分享链接。托管版可在 besidka.com 直接使用，也可自托管，项目设计运行于 Cloudflare Workers（含 D1 数据库）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK 模式：自有 API key 接入 7 家 LLM 提供商及 Vercel/Cloudflare/OpenRouter 网关
- 深度研究：最多读取 200 个来源并生成带链接的后台报告
- 语音对话支持 OpenAI GPT-Live、Gemini Live、Grok Voice
- 聊天分支、公开分享链接与按消息计价展示

## 适用场景

- 每天用 AI 做搜索、翻译、读 PDF、写代码但不想再付订阅费
- 在一个界面里使用多家提供商的模型
- 自托管一个私有的 AI 聊天前端

## 场景标签

`聊天机器人` `语音 Agent` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L1: # Besidka: open-source BYOK AI chat
> L3: Besidka is an open-source BYOK (bring your own key) AI chat app. Pay the AI provider only for what you use, see the 
> L43: - **BYOK (Bring Your Own API Key):** Use your API keys from any supported LLM provider (Anthropic, Google, OpenAI, 

## 星数曲线

```mermaid
xychart-beta
    title "besidka/besidka 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-18", "2026-12-30"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-12-01 30 → 2026-12-30 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `445c4287ea90` · [字段定义](../../DATASET.md)*
