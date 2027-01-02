# wawo-123/freedive

⭐ 9 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/wawo-123/freedive) · [官网](https://veryusefultools.com) · 个人维护 · 中文 README

**Windows 原生桌面 AI 代理：语音+屏幕理解操控电脑**

面向 Windows 10/11 的原生桌面 AI 代理，为 macOS 项目 freefall 的 Windows 移植与扩展。以悬浮条形式提供全双工语音交互（WASAPI loopback + WebRTC AEC + barge-in）、12 种语音识别预设（含离线 Faster-Whisper 与 Qwen3-ASR）、可切换 TTS 引擎、UIA+OCR 桌面定位与只读屏幕问答、多模式 Windows Paint 绘画工作室、可断点续跑的多步执行、本地文件搜索与 40+ Windows 设置快捷方式。分发为 x64 MSI 安装包，也可从源码运行。AGPL-3.0 许可，另有商业入口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2–9 ms 确定性本地快速路径，零 LLM 往返执行应用启动/计算器/设置页等操作
- 全双工语音：WASAPI loopback + WebRTC AEC，TTS 期间保持麦克风开启并可打断
- 12 种 STT 预设，含离线 Faster-Whisper 与 Qwen3-ASR（0.6B/1.7B）
- 多模式 Painting Studio：手绘矢量、参考图垫底、多轮视觉复查与就地重上色

## 适用场景

- 用语音指令操控 Windows 应用、搜索文件与打开系统设置
- 对屏幕内容进行只读问答与标注
- 让代理在 Windows Paint 中逐步执行绘画任务
- 无 NVIDIA GPU 时切换云端中文语音识别

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L19: **Freedive** is a native **Windows desktop AI agent** developed by **@wawo-123** — a full Windows 10/11 port and en
> L70: |**Speech Input (STT)**|Single STT pipeline|**12 presets**: built-in offline **Faster-Whisper** & **Qwen3-ASR (`0.6
> L95: > | **1. Main Brain (Planner · Vision LLM API)** | **Yes** | **Settings → General** | Sees your screen and plans ac

## 星数曲线

```mermaid
xychart-beta
    title "wawo-123/freedive 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 11
    line [6, 8, 10, 9, 9]
```

2026-12-26 6 → 2027-01-02 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4576e44ed66e` · [字段定义](../../DATASET.md)*
