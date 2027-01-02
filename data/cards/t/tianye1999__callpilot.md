# tianye1999/callpilot

⭐ 54 · Python · Apache-2.0 · 推送 2026-11-06 · [GitHub](https://github.com/tianye1999/callpilot) · [官网](https://tianye1999.github.io/callpilot/) · 个人维护 · 中文 README

**把 4G 模组变成 AI 电话代理：接打电话、收发短信、过 IVR**

CallPilot 通过 Quectel EC20/EG25 4G 模组的 AT 指令事件驱动真实蜂窝通话（非 VoIP），由实时语音模型代接来电、外呼、收发短信（含中文 UCS2）、按键导航 IVR 菜单，并对每通电话录音、生成转写与摘要。语音链路支持云端实时 speech-to-speech（Qwen Omni / OpenAI Realtime / Doubao）或本机 VAD→STT→LLM→TTS 流水线（文本大脑默认 DeepSeek）。提供签名的 macOS DMG 与源码运行方式，需自备模组硬件与含语音短信服务的 SIM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 EC20/EG25 模组 AT 事件（RING→ATA）驱动真实蜂窝通话，非屏幕自动化或 SIP
- 云端实时语音（Qwen Omni/OpenAI Realtime/Doubao）与本机 VAD→STT→LLM→TTS 双链路
- AI 工具调用支持发短信、挂断、读取验证码、DTMF 按键，附录音/转写/延迟指标/LLM 摘要
- 提供任务预设库、批量白名单外呼、动态场景提示词与短信转发邮箱

## 适用场景

- 用自己的 SIM 号让 AI 代接来电并按目标通话
- 批量外呼做预设任务（如预约、咨询）
- 通过 AI 导航 IVR 菜单并自动读取验证码短信
- 在本机私有环境处理通话录音与摘要

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L10: CallPilot turns a **~$20 4G modem into a realtime AI phone agent**. It answers your
> L25: - 🧠 **Bring your own brain** — realtime speech-to-speech via **Qwen Omni / OpenAI Realtime / Doubao**, or a fully *
> L53: - **AI brain:** this physical-SIM product branch defaults to local speech models +

## 星数曲线

```mermaid
xychart-beta
    title "tianye1999/callpilot 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 43 --> 55
    line [44, 45, 46, 47, 48, 49, 50, 51, 54, 54]
```

2026-12-04 44 → 2027-01-02 54（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `16aefd5f3eba` · [字段定义](../../DATASET.md)*
