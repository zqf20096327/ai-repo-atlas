# besidka/besidka

⭐ 32 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/besidka/besidka) · [官网](https://besidka.com) · 个人维护 · 中文 README

**BYOK 自托管 AI 聊天应用：自带 API key 按量付费多模型对话**

开源的 BYOK（自带 key）AI 聊天应用，用户在各服务商开发者控制台创建 API key 后接入，按用量付费，每条消息显示价格，可在同一对话中切换多家模型。功能包括网页搜索、推理模式、图像生成、深度研究报告、文件附件、对话分支、分享链接、Projects 组织与记忆管理。面向每天使用 AI 做搜索、翻译、PDF、图像或代码、不愿再付订阅费的用户。设计为运行在 Cloudflare Workers 上，提供托管站点，也可自托管部署。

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

- BYOK：接入 Anthropic、Google、OpenAI、xAI、DeepSeek、Moonshot AI、Qwen 等 provider 的自有 key
- 多模型同一对话切换，按消息显示价格，无订阅无加价
- 深度研究 agent 异步生成带引用报告，按任务计费
- 对话分支、分享链接、Projects 记忆与文件管理

## 适用场景

- 用各家 API key 在一个界面里管理日常 AI 对话
- 按消息价格控制 AI 使用成本
- 自托管私有化的多模型聊天服务

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L1: # Besidka: open-source BYOK AI chat
> L3: Besidka is an open-source BYOK (bring your own key) AI chat app. Pay the AI provider only for what you use, see the 
> L43: - **BYOK (Bring Your Own API Key):** Use your API keys from any supported LLM provider (Anthropic, Google, OpenAI, 

## 星数曲线

```mermaid
xychart-beta
    title "besidka/besidka 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-03", "2026-12-18", "2026-12-21"]
    y-axis "stars" 27 --> 33
    line [28, 30, 31, 32, 32]
```

2026-11-22 28 → 2026-12-21 32（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `2f36d7dcdb2b` · [字段定义](../../DATASET.md)*
