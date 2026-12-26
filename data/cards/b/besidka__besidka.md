# besidka/besidka

⭐ 32 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/besidka/besidka) · [官网](https://besidka.com) · 组织维护

**BYOK 自托管 AI 聊天应用：自带 API key 多模型聊天**

开源的 BYOK（自带密钥）AI 聊天应用：用户在各 LLM 提供商控制台创建 API key 后接入，按用量付费，每条消息显示价格，可在同一聊天中切换多个模型，无订阅与加价。功能含联网搜索、推理模式、图像生成、深度研究 agent、文件附件、聊天分支与分享链接、Projects 组织等。面向每天使用 AI 做搜索、翻译、PDF、图片或代码且愿意管理 API key 的用户。设计为运行在 Cloudflare Workers 上，本地仅支持开发预览。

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

- BYOK：接入 Anthropic、Google、OpenAI、xAI、DeepSeek、Moonshot AI、Qwen 的 API key，可经 Vercel/Cloudflare/OpenRouter 网关路由
- 同一聊天中切换多个模型，每条消息显示价格
- 深度研究 agent 异步产出带引用报告，联网搜索支持 Brave/Exa 与各提供商原生搜索
- 聊天分支、分享链接（可设过期与索引控制）、Projects 共享指令与记忆

## 适用场景

- 用自己各家的 API key 在一个界面里使用多个模型
- 按消息价格控制 AI 使用成本，替代订阅制聊天应用
- 部署到 Cloudflare Workers 自托管私有聊天服务

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Besidka is an open-source BYOK (bring your own key) AI chat app. Pay the AI provider only for what you use, see the 
> L43: - **BYOK (Bring Your Own API Key):** Use your API keys from any supported LLM provider (Anthropic, Google, OpenAI, 

## 星数曲线

```mermaid
xychart-beta
    title "besidka/besidka 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-18", "2026-12-26"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-27 30 → 2026-12-26 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ef7d8897a3d1` · [字段定义](../../DATASET.md)*
