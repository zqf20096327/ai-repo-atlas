# starixs/StarDive

⭐ 539 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/starixs/StarDive) · [官网](https://starixs.github.io/StarDive/) · 个人维护 · 中文 README

**中文语音控制 Mac/Windows 桌面的 GUI Agent**

基于 Freefall 开发的桌面语音助手，支持中文语音与文字指令操作 macOS 和 Windows。提供四种模式：指导（标注讲解）、预演（演示计划）、后台（控件级执行）、前台（真实键鼠）。官方发行版经锐识调用豆包 Seed 2.2 Turbo 做屏幕理解与操作规划，语音可选用 Qwen3-ASR、SenseVoice 或本机 Whisper/Ollama；源码构建可自备密钥或本地模型。源码全部公开，新增部分采用 PolyForm Noncommercial 1.0.0，限非商用。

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

- 四种操作模式：指导、预演、后台控件执行、前台真实键鼠
- 语音识别可切换 SenseVoice、Qwen3-ASR 或本机 Whisper 服务
- 提供 MCP 标准输入输出服务，11 个工具供其他 Agent 调用
- 跨平台：macOS（DMG/源码）、Windows（EXE/MSI）、Linux（AppImage）

## 适用场景

- 用中文语音让电脑完成搜索、输入等日常操作
- 先让模型指出按钮位置再决定是否授权执行
- 把桌面操作能力通过 MCP 接入其他 Agent

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L8: **StarDive** 由 Starixs 基于 Freefall 独立开发，针对 macOS 和 Windows 上的中文语音操作做了优化。你可以用语音或文字让它指出按钮、预演步骤，也可以授权它帮你点击和输入。
> L10: 官方发行版通过锐识调用字节跳动的豆包 Seed 2.2 Turbo 理解你共享的画面并规划操作。想把录音留在本机，可以选用阿里通义千问 Qwen3-ASR 转写语音。
> L50: |指导|「第二条结果在哪儿？指给我看。」|模型讲解和标注，你来点击。|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `08318b75321f` · [字段定义](../../DATASET.md)*
