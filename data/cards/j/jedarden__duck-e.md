# jedarden/duck-e

⭐ 57 · Python · MIT · 推送 2026-11-14 · [GitHub](https://github.com/jedarden/duck-e) · [官网](https://jedarden.com/projects/ducke/) · 个人维护

**浏览器语音橡皮鸭调试助手，经 OpenAI Realtime API 实时对话**

DUCK-E 是一个面向开发者的浏览器语音助手：用户口头描述问题，系统经 FastAPI 后端在浏览器与 OpenAI Realtime API 之间建立 WebRTC 会话，由 Whisper/gpt-4o-transcribe 转录、Realtime API 生成理解与语音回复。后端提供服务器端工具（天气、网页搜索、URL 抓取）与按用户持久记忆（JWT/Google OAuth 或可信反代标头标识）。限制：必需具 Realtime API 权限的 OPENAI_API_KEY，语音按用量计费；内置会话/小时花费上限与熔断、每 IP 限速、SSRF 防护等机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WebRTC 全双工语音对话，11 个 Realtime API 音色可中途切换
- 服务器端工具：Open-Meteo 天气、gpt-4o-mini 网页搜索、SSRF 防护的 URL 抓取
- 按用户持久记忆（类别、置信度、时间衰减），支持 Google OAuth/JWT 标识
- 成本保护：会话/小时上限、熔断开关与客户端实时费用显示

## 适用场景

- 口头向 AI 解释代码问题，让它提问与回应来辅助梳理思路
- 需要语音交互并即时查天气、网页资料的对话助手
- 自托管语音助手并控制每人使用成本

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **DUCK-E** (Digitally Unified Conversational Knowledge Engine) is a browser-based voice assistant for rubber-duck de
> L18: 3. Speech is transcribed by OpenAI Whisper-1; the Realtime API handles both understanding and voice response native
> L63: - **An `OPENAI_API_KEY` with Realtime API access.** DUCK-E cannot hold a conversation without one. Voice sessions a

## 星数曲线

```mermaid
xychart-beta
    title "jedarden/duck-e 星数(近 6 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-15", "2026-12-03"]
    y-axis "stars" 53 --> 58
    line [54, 55, 54, 56, 57, 57]
```

2026-10-31 54 → 2026-12-03 57（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7dd8f2e473db` · [字段定义](../../DATASET.md)*
