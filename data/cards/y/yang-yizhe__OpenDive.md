# yang-yizhe/OpenDive

⭐ 61 · Swift · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yang-yizhe/OpenDive) · 个人维护 · 中文 README

**macOS 语音优先桌面 AI 操作器：说话即可让 AI 操控 Mac**

纯 Swift 6 编写的 macOS 桌面操作应用，通过语音驱动 AI 操作桌面。本地语音管线（FluidAudio VQE、Silero VAD、SenseVoice ASR、Kokoro TTS）全部在设备上运行，Smart Turn CoreML 做语义断句判定；简单指令走零网络本地快速路径，复杂操作将可访问性树摘要与 Set-of-Mark 截图发送到 DeepSeek 等云端模型执行。要求 macOS 14+ 与 Apple Silicon，提供 DMG 安装包与源码构建，BYOK 模式，API key 存于 Keychain。v0.1.0 初始版本，仅 ad-hoc 签名未公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地语音级联：Silero VAD + Smart Turn 语义断句 + SenseVoice ASR + Kokoro TTS 全在设备上
- 本地快速路径处理打开应用、滚动、翻页、音量等指令，无需网络
- 读取可访问性树并以 AX/CGEvent 回退方式点击、输入、快捷键操作
- 防护机制：幂等锁、动作后稳定窗口、过期动作失效、步数与无进展熔断

## 适用场景

- 用语音让 AI 代为操作 Mac 上的应用与网页
- 免手动操作完成跨应用任务（如读邮件、写邮件、汇总页面）
- 需要本地处理音频、只发送当前感知数据给模型提供方的隐私场景

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Talk to your Mac. OpenDive listens locally, understands when you have finished speaking, and operates your desktop 
> L30: OpenDive is a **100% native Swift 6 macOS desktop operator**. It combines an on-device voice cascade, semantic end-
> L68: |**Cloud CUA**|Full AX summary + latest Set-of-Mark image are sent to DeepSeek. Actions stream back as NDJSON and e

## 星数曲线

```mermaid
xychart-beta
    title "yang-yizhe/OpenDive 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 10 --> 65
    line [14, 22, 23, 39, 61]
```

2026-12-17 14 → 2026-12-22 61（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `92d038a2a0ee` · [字段定义](../../DATASET.md)*
