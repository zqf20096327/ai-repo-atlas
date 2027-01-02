# romiluz13/whatsapp_ai

⭐ 48 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/romiluz13/whatsapp_ai) · 个人维护

**给 WhatsApp Web 用户用 AI 总结群聊并回答群消息问题**

开源 Chrome 扩展加 Node.js 后端：通过 whatsapp-web.js 连接 WhatsApp 账号，读取群组消息后调用 OpenAI API（默认 gpt-4o-mini）生成长对话摘要，并支持基于会话内容的问题回答。前端为 HTML/CSS/原生 JavaScript 的扩展面板，后端用 Express + TypeScript，API key 可存于浏览器本地或后端 .env。后端仅监听本机且无密码，README 明确提示本机程序与其他扩展可读取聊天与配对二维码、消耗 OpenAI 额度。需 Chrome 加载未打包扩展并自建后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WhatsApp Web 内一键生成群聊摘要（默认 gpt-4o-mini，模型可配置）
- 基于群组实际消息内容的问答
- API key 支持浏览器本地存储或后端 .env 两种方式
- 后端仅监听本机并拒绝外部站点请求

## 适用场景

- 快速了解积压的 WhatsApp 群聊讨论要点
- 在群聊中直接查找某条信息的答案
- 自托管后端并接入自己的 OpenAI key 使用

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L19: WhatsApp Group Insights AI is an open-source Chrome extension that brings the power of Large Language Models (LLMs)
> L27: * **🤖 AI-Powered Summaries:** Instantly get the gist of long group chats. No more endless scrolling!
> L28: * **❓ Intelligent Q&A:** Ask specific questions about any group conversation and get answers based on the actual me

## 星数曲线

```mermaid
xychart-beta
    title "romiluz13/whatsapp_ai 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-12-31 48 → 2027-01-02 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0644371a644c` · [字段定义](../../DATASET.md)*
