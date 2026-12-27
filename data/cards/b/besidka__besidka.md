# besidka/besidka

⭐ 32 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/besidka/besidka) · [官网](https://besidka.com) · 个人维护

**BYOK 开源自托管 AI 聊天应用：自带 API key 按量付费**

开源的 BYOK（bring your own key）聊天应用：用户在多个 LLM 提供商创建自己的 API key 并接入，单聊窗口内切换使用各提供商模型，每条消息显示价格，无订阅与加价。功能包括推理模式、网页搜索、Deep Research（读取最多 200 个来源生成带链接报告）、语音对话、图像生成、Mermaid 图渲染、文件附件、聊天分支与分享链接。产品形态为托管站点 besidka.com，同时提供源码在 Cloudflare Workers 上自托管部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK 接入 Anthropic/Google/OpenAI/xAI/DeepSeek/Moonshot/Qwen 等提供商并经网关路由
- Deep Research 后台运行，最多读取 200 个来源生成带链接报告
- 语音对话（GPT-Live/Gemini Live/Grok Voice）与每消息计价显示
- 聊天分支、分享链接、Projects 组织与记忆功能

## 适用场景

- 每天用 AI 做搜索、翻译、读 PDF，不想再付订阅费
- 把多家提供商的模型放在同一个聊天界面里切换
- 自托管一套私有聊天服务并使用自己的 API key

## 场景标签

`聊天机器人` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: Besidka is an open-source BYOK (bring your own key) AI chat app. Pay the AI provider only for what you use, see the 
> L43: - **BYOK (Bring Your Own API Key):** Use your API keys from any supported LLM provider (Anthropic, Google, OpenAI, 

## 星数曲线

```mermaid
xychart-beta
    title "besidka/besidka 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-18", "2026-12-27"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-28 30 → 2026-12-27 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2e4c51dfb74c` · [字段定义](../../DATASET.md)*
