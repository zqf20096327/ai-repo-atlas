# YuyanYYt/AirCue

⭐ 66 · Swift · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/YuyanYYt/AirCue) · 个人维护 · 中文 README

**macOS/Android 实时语音视觉助手：听懂指令看懂屏幕替你操作**

开源多模态实时助手，提供 macOS 14+（Swift/Rust）桌面端与 Android 11–16（Kotlin/Compose）预览版。通过语音与屏幕视觉理解界面，规划并执行点击、输入、滑动、移动目标追踪、多步任务与屏幕标注协作，支持随时打断与人工接管。多模型接入架构：官方 GPT 订阅 OAuth 直连或任意 OpenAI 兼容视觉模型，语音通道可选 WebRTC、Realtime WebSocket、国内流式 ASR（豆包/百炼/Apple Speech）。本地 Rust 安全策略内核拦截高危操作，密钥仅存本机。macOS 需 Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全双工实时交互：WebRTC/Realtime WebSocket 双通道，语音打断与全局急停
- 屏幕操作执行：点击/输入/滑动/圈选标注，含 20Hz 移动目标持续追踪
- 官方 GPT 订阅 OAuth 直连与任意 OpenAI 兼容视觉模型自由组合
- 本地 Rust 安全策略内核：毫秒级高危操作拦截与双层脱敏

## 适用场景

- 在 Mac 上用语音让 AI 替我完成桌面点击、输入等多步操作
- 在 Android 手机上通过无障碍服务执行语音下达的界面任务
- 需要边说边做、随时叫停并人工接管的屏幕协作场景

## 场景标签

`语音 Agent` `多模态` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L34: **AirCue** 是一款开放的多模态实时语音与屏幕操作助手，同时提供 **macOS 原生桌面端**（最新 `v0.7.1`）与 **Android 移动端**（最新预览版 `android-v0.1.1-preview.1`
> L36: 两个客户端均采用开放的多模型接入架构，macOS 端支持 **官方 GPT 订阅直连** 与任意 OpenAI 兼容视觉模型，并可自由组合 WebRTC 音视频、Realtime WebSocket 或国内流式语音识别（豆包双向流
> L60: - **全双工 Live 交互与 0ms 流式语义松手**：支持 WebRTC 音视频与 Realtime WebSocket 双向通道，也支持流式 ASR 边说边做、非 Live 提前分句与条件等待；检测到新语音或松手语义立即冻

## 星数曲线

```mermaid
xychart-beta
    title "YuyanYYt/AirCue 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 24 --> 69
    line [27, 33, 34, 53, 55, 66, 66]
```

2026-12-25 27 → 2027-01-02 66（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2fd61bbd6823` · [字段定义](../../DATASET.md)*
