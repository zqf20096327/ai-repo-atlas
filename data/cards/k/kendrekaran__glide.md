# kendrekaran/glide

⭐ 190 · Swift · MIT · 推送 2026-12-16 · [GitHub](https://github.com/kendrekaran/glide) · 个人维护

**语音/文字驱动的 macOS 实时电脑操作菜单栏应用**

Glide 是一个开源 macOS 菜单栏应用，用户通过键入或语音下达指令，由 AI 模型实时执行点击、输入、滚动等操作。运行中可随时追加指令（steer）、按两下 Escape 停止、移动鼠标即接管暂停，对不可逆操作（发消息、购买、删除）先请求确认。语音路径先用 Apple 语音识别，停顿时用 Cohere Transcribe 2.0 Nano（本地 Neural Engine 运行，约 600 MB 下载）重新转写。无服务端无账号，指令与屏幕内容直连所选 provider 或完全本地。需 macOS 14+、Apple Silicon 或 Intel，从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音或文字指令驱动 AI 实时操作 Mac（点击/输入/滚动）
- 支持 Claude Code 订阅、多 provider API key 及 Ollama/LM Studio 本地离线运行
- 执行中可随时改指令、抢鼠标接管、操作前逐步确认
- 本地 Cohere Transcribe 2.0 Nano 语音转写，运行于 Neural Engine

## 适用场景

- 动口不动手地完成打开网页、回复消息、开关设置等日常操作
- 需要全程本地离线运行的语音控制电脑场景
- 对隐私敏感、要求指令不经过第三方服务器的用户
- 中途改变主意时随时打断或纠正 AI 的操作

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L3: Glide is an open-source macOS menu-bar app that lets an AI model operate your Mac in real time. You tell it what you
> L5: You choose the model. Glide works with your Claude subscription through the local Claude Code CLI, with OpenCode's f
> L62: - macOS 14 Sonoma or later, on Apple Silicon or Intel.

## 星数曲线

```mermaid
xychart-beta
    title "kendrekaran/glide 星数(近 12 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 80 --> 201
    line [90, 145, 164, 172, 176, 186, 187, 189, 188, 191, 190, 190]
```

2026-12-18 90 → 2027-01-02 190（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f1ae4065d32d` · [字段定义](../../DATASET.md)*
