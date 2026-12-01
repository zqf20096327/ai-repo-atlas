# compnew2006/MetaAI-Free-Hermes-Agent

⭐ 42 · TypeScript · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/compnew2006/MetaAI-Free-Hermes-Agent) · [官网](https://github.com/compnew2006/SMART_Studio_meta.ai_free) · 个人维护

**自托管 Go API：免 API key 封装 Meta AI 供 Hermes Agent 等调用**

自托管的 Go 服务，通过浏览器 cookie 认证访问 Meta AI（Muse Spark），对外暴露 OpenAI 兼容端点（/v1/chat/completions）及 /chat、/image、/video 等 REST 接口，支持文本对话、图片生成与分析、异步视频生成；附带 React 19 的 SMART Studio 前端，提供 11 个营销/设计类工作室。设计上作为 Hermes Agent 的自定义 LLM provider，供 Telegram/WhatsApp/Web 等渠道使用。要求 Go 1.21+ 与 Node.js 18+，cookie 会周期性过期需手动更新，仅 TTS 依赖 Gemini API key。声明仅供教育用途，非 Meta 官方集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免 API key：通过 cookie 认证访问 Meta AI（Muse Spark）
- 提供 OpenAI 兼容代理端点（/v1/chat/completions），可接入 Hermes Agent 等客户端
- REST API 覆盖对话、图片生成/分析、异步视频生成
- React 19 前端含 11 个营销与设计工作室

## 适用场景

- 在 Telegram/WhatsApp 上免费使用 Meta AI 对话
- 把 Meta AI 配置为 Hermes Agent 的自定义 LLM provider
- 自托管生成营销图片、视频与多帖campaign文案

## 场景标签

`聊天机器人` `视频生成` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L15: > 💡 **What is this?** A self-hosted Go API that wraps Meta AI (powered by Muse Spark) into an OpenAI-compatible end
> L75: Hermes Agent talks to `metaai-go` using the **OpenAI-compatible proxy** (`/v1/chat/completions`). This means Hermes

## 星数曲线

```mermaid
xychart-beta
    title "compnew2006/MetaAI-Free-Hermes-Agent 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-19", "2026-11-23", "2026-11-30", "2026-12-01"]
    y-axis "stars" 29 --> 43
    line [32, 33, 30, 38, 39, 40, 41, 42, 42]
```

2026-10-29 32 → 2026-12-01 42（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `bfc8ba939b5d` · [字段定义](../../DATASET.md)*
