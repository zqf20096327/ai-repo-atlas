# ayushcmd/AyushLM

⭐ 59 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/ayushcmd/AyushLM) · [官网](https://ayushlm.pages.dev) · 个人维护

**个人版 AI 助手平台：让访客通过对话了解 Ayush Raj**

由个人开发者构建的隐私优先个人 AI 应用，将作者的验证知识、技术经历与项目整理为 Cloudflare D1 结构化知识库，通过规则引擎确定性检索、RAG 与多家模型推理，以自然对话对外提供。提供独立应用、可嵌入个人主页的 iframe 版本（/embed）与 OpenAI 兼容的 Developer API 三种接入面，另有 WebSocket 双向实时语音（Gemini Live）与需登录的 Owner Studio 管理后台。README 未给出安装部署步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性检索 + D1 知识库 + RAG 的混合回答链路
- OpenAI 兼容 Developer API（POST /v1/chat/completions，模型标识 ayushlm-v1）
- Gemini Live 实时语音：16 kHz 输入 / 24 kHz 播放、barge-in 与语音同意流程
- 嵌入模式强制匿名公共范围，支持 iframe 主题同步与来源白名单

## 适用场景

- 在个人作品集网站内嵌对话助手向访客介绍自己
- 用 API key 在自定义前端接入该知识问答服务
- 通过 Owner Studio 管理知识库、API key 与评测

## 场景标签

`AI 助手` `RAG` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L27: **AyushLM** is a centralized, privacy-first AI application developed by **Ayush Raj (`ayushcmd`)** to make his veri
> L29: It combines deterministic fact retrieval, a structured Cloudflare D1 knowledge base, retrieval-augmented generation

## 星数曲线

```mermaid
xychart-beta
    title "ayushcmd/AyushLM 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-20", "2026-12-30", "2027-01-01"]
    y-axis "stars" 48 --> 62
    line [49, 59, 61, 60, 59, 60, 59, 59]
```

2026-12-03 49 → 2027-01-01 59（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `55427e7521de` · [字段定义](../../DATASET.md)*
