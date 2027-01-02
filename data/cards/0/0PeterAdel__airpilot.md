# 0PeterAdel/airpilot

⭐ 12 · Kotlin · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/0PeterAdel/airpilot) · [官网](https://0peteradel.github.io/airpilot/) · 个人维护

**安卓语音与视觉 AI 代理：用自己的密钥控制手机应用**

开源 Android 应用（850 KB 通用 APK，Android 11–16），通过无障碍服务以语音与屏幕理解控制手机应用：支持应用启动、应用内搜索深链、快捷指令（计时器/闹钟/拨号预填）与复合宏。默认使用 Google AI Studio 免费 Gemini Live 双向语音+屏幕 WebSocket；另支持 OpenRouter OAuth PKCE 一键登录、Groq、本地 Ollama 及自定义 OpenAI 兼容端点。用户密钥以 AES-256-GCM 存于 AndroidKeyStore，本地 SQLite 存储偏好与 App Playbooks，无代理服务器、无订阅。含完整阿拉伯语 RTL 支持与双语即时命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemini Live 实时双向语音+屏幕 WebSocket，含 barge-in 与自动重连
- 多提供商：OpenRouter OAuth PKCE、Groq、本地 Ollama、自定义 OpenAI 兼容端点
- 本地 SQLite 记忆与 App Playbooks，密钥 AES-256-GCM 加密存储
- 阿拉伯语 RTL 原生支持与双语 open_app（<200ms）

## 适用场景

- 用语音让手机搜索 YouTube、查 Google Maps 附近咖啡
- 无网络代理服务器、用自己的免费 API 密钥运行手机 AI 代理
- 阿拉伯语用户的语音控制与 RTL 交互
- 通过局域网 Ollama 本地私有运行

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Open-source, free-tier-friendly Android voice &amp; vision agent.
> L53:  - Google AI Studio powers Live Voice by default; OpenRouter (`:free` models + 1-tap OAuth PKCE), Groq, local Ollam
> L51: - **Live Voice First (Free Gemini Live) &amp; Multi-Provider**

## 星数曲线

```mermaid
xychart-beta
    title "0PeterAdel/airpilot 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 13
    line [3, 4, 8, 12, 12]
```

2026-12-21 3 → 2027-01-02 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d00095f92e7a` · [字段定义](../../DATASET.md)*
