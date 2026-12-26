# ferronatin/openbear

⭐ 3 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ferronatin/openbear) · [官网](https://openbear.dev) · 个人维护

**给商家把 WhatsApp 接上 AI 客服代理的开源框架**

面向想在 WhatsApp 上自动应答客户的商家：接入一个号码并配置 personality 与 knowledge.md 后，代理可回答咨询、处理预订与订单，无法处理时按关键词或模型判断转接人工。支持任选模型后端、按钮/列表/轮播等富消息、按联系人记忆、自定义工具与插件，对话以 JSON 文件本地存储可自托管。注意：WhatsApp 连接为非官方协议，ChatGPT 登录方式非官方接口，生产环境建议用 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型后端：Anthropic/OpenAI/OpenRouter/Groq/Ollama 或免 API key 的 ChatGPT 登录
- 仅依据 knowledge.md 陈述事实（营业时间、价格、地址），降低编造
- 按联系人的短期历史加长期事实记忆，关键词或模型触发人工转接
- 照片与语音消息识别、自定义 TypeScript 工具与插件钩子

## 适用场景

- 让顾客在 WhatsApp 上完成预约、下单等自助操作
- 无法应答时自动转人工并提醒店主
- 在自有服务器上托管客服机器人并保留对话数据

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3:  Open source AI agent for WhatsApp. Connect a number, give it a personality and your business info, and OpenBear ans
> L64:  WhatsApp ──► BerryProtocol ──► OpenBear agent ──► your model (Claude, GPT, Ollama, ChatGPT…)

## 星数曲线

```mermaid
xychart-beta
    title "ferronatin/openbear 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8259f446a361` · [字段定义](../../DATASET.md)*
