# starixs/StarDive

⭐ 539 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/starixs/StarDive) · [官网](https://starixs.github.io/StarDive/) · 个人维护 · 中文 README

**用中文语音控制 Mac 和 Windows 桌面的 GUI Agent**

桌面语音操作 Agent：以语音或文字下达指令，模型对共享画面与控件文字做理解并规划操作，提供指导（标注讲解）、预演（只展示计划）、后台（控件执行）和前台（真实键鼠）四种模式，已执行操作不自动撤销。官方发行版经锐识账号按积分调用豆包 Seed 2.2 Turbo；语音可本地转写（SenseVoice/Qwen3-ASR/Whisper）。提供 macOS DMG、Windows EXE/MSI、Linux AppImage，也可从源码构建或通过 MCP 接入其他 Agent。新增部分采用 PolyForm Noncommercial 许可，限非商用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 指导/预演/后台/前台四种操作模式，支持先看标注再决定授权
- 本地语音转写可选 SenseVoice、Qwen3-ASR 或本机 Whisper，录音可留在本机
- 提供 MCP 标准输入输出服务（11 个工具）供其他 Agent 调用
- 覆盖 macOS、Windows x64、Linux X11/Wayland 平台

## 适用场景

- 语音或文字让助手指出界面按钮位置并预演操作步骤
- 授权助手在指定应用内代为点击和输入
- 通过 MCP 让其他 Agent 调用桌面操作工具

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: **StarDive** 由 Starixs 基于 Freefall 独立开发，针对 macOS 和 Windows 上的中文语音操作做了优化。你可以用语音或文字让它指出按钮、预演步骤，也可以授权它帮你点击和输入。
> L10: 官方发行版通过锐识调用字节跳动的豆包 Seed 2.2 Turbo 理解你共享的画面并规划操作。想把录音留在本机，可以选用阿里通义千问 Qwen3-ASR 转写语音。
> L121: ## 连接其他 Agent

## 星数曲线

```mermaid
xychart-beta
    title "starixs/StarDive 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 588
    line [49, 87, 283, 539]
```

2026-12-21 49 → 2026-12-24 539（+490）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f2a2d0e859e8` · [字段定义](../../DATASET.md)*
