# RKHJ-XNWU/Kewe

⭐ 4 · JavaScript · 推送 2026-12-06 · [GitHub](https://github.com/RKHJ-XNWU/Kewe) · 个人维护 · 中文 README

**Android Termux 本地大模型工作台：语音通话/同传/ADB 自动化**

以 Android Termux 为主要运行环境的本地大模型工作台：后端 Dart、前端原生 HTML/CSS/JS，会话、配置与文件保存在本机，无需数据库或前端构建工具。当前可用模型通道为 DeepSeek 与豆包/火山方舟，历史中转站通道已停用。功能覆盖实时语音/音视频通话、屏幕共享、同声传译（含字幕与断线重连）、Edge TTS 兜底朗读，以及基于 ADB 与 ADBKeyboard 的中文/emoji 自动化。后台播放按 ffplay→AAudio→sox 顺序回退。多语言语音通话因上游语种限制暂停开发，同传 AST 2.0 持续维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DeepSeek 与豆包/火山方舟两条模型通道，数据默认保存在本机
- 同声传译含 S2T/S2S 通道、字幕跟随、断线重连与三种回声模式
- 后台通话播放按 ffplay→AAudio→sox 顺序回退，不依赖 PulseAudio
- ADB + ADBKeyboard 实现中文/emoji 自动化输入

## 适用场景

- 在手机 Termux 里直接与大模型进行语音/视频通话
- 用手机做实时同声传译并查看字幕
- 通过 ADB 自动化在手机上执行中文输入操作
- 在 Linux/macOS 桌面以 Dart + Python + ffmpeg 运行后端

## 场景标签

`语音 Agent` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L7: Kewe 是一个以 Android Termux 为主要运行环境的本地大模型工作台。后端使用 Dart，前端使用原生 HTML、CSS 与 JavaScript；会话、配置和文件默认保存在本机，无需单独部署数据库或前端构建工具。
> L9: 当前可用模型通道为 **DeepSeek（ds）** 与 **豆包 / 火山方舟（db）**。历史中转站通道（st / relay）已在前后端停用，本文不再提供其使用方法。
> L146: 同传的 S2T/S2S 通道、字幕、断线重连、`denoise` 与三种回声模式均保留并持续维护；中英通话不受影响。多语言通话的恢复条件仍是上游开放对应能力。

## 星数曲线

```mermaid
xychart-beta
    title "RKHJ-XNWU/Kewe 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-08"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-06 4 → 2026-12-08 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `4b989309b4fa` · [字段定义](../../DATASET.md)*
