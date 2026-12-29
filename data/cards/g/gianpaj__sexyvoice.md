# gianpaj/sexyvoice

⭐ 33 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/gianpaj/sexyvoice) · [官网](https://sexyvoice.ai) · 个人维护

**面向内容创作者与开发者的语音克隆、AI 通话与文本转语音平台**

将语音生成、语音克隆与实时 AI 语音通话整合到一个 Web 应用：支持 24+ 种语言的语音生成、28 种语言的语音克隆（最少 10 秒音频）以及与 AI 角色的实时通话。语音由 Google Gemini 与 xAI Grok 模型提供，音频转写用 Whisper 离线完成。平台采用积分计费、Google 登录、Stripe 支付，开发者可通过外部 API 以同一积分余额生成语音。部署依赖 Supabase、Cloudflare R2、Upstash Redis、Replicate/fal.ai 等多项第三方服务与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24+ 语言语音生成与 28 语言语音克隆（10 秒样本起）
- 35 个 Gemini/Grok 公共语音及 6 个内置通话语音
- 与 AI 角色的实时语音通话（LiveKit worker）
- Whisper 离线音频转写（30+ 语言）与外部语音生成 API

## 适用场景

- 为视频或播客批量生成多语言配音
- 用自己的声音样本克隆出一个可用语音
- 与设定好性格和声音的 AI 角色实时通话
- 通过 API 在自己的应用中调用语音生成

## 场景标签

`语音 Agent` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L25: SexyVoice.ai brings voice generation, voice cloning, and live AI calls into one app.
> L35: - **AI Voice Generation**: Create realistic voices powered by Google Gemini, xAI Grok, and additional TTS models

## 星数曲线

```mermaid
xychart-beta
    title "gianpaj/sexyvoice 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-27", "2026-12-29"]
    y-axis "stars" 27 --> 34
    line [28, 29, 31, 32, 33, 33]
```

2026-11-30 28 → 2026-12-29 33（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `876b4872b991` · [字段定义](../../DATASET.md)*
