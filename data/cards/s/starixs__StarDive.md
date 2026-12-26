# starixs/StarDive

⭐ 810 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/starixs/StarDive) · [官网](https://starixs.github.io/StarDive/) · 个人维护 · 中文 README

**中文语音控制 Mac 和 Windows 桌面的 GUI agent 助手**

基于 Freefall 独立开发的桌面语音 agent：用语音或文字让模型指出按钮、预演操作步骤，或在授权后代为点击和输入。提供指导/预演/后台/前台四种模式，语音识别可选云端（锐识、千问实时语音）或本机（SenseVoice、Qwen3-ASR、Whisper）；屏幕理解与规划由豆包 Seed 等模型完成。开源自编译版支持自有 API Key、本地模型与自定义 OpenAI 兼容接口；官方发行版使用锐识账号按积分计费。新增代码采用 PolyForm Noncommercial 非商业许可，上游 MIT 部分继续有效。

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

- 指导/预演/后台/前台四种操作模式
- 本地语音转写可选 SenseVoice、Qwen3-ASR、Whisper
- MCP 接入提供 11 个工具供其他 Agent 调用
- 跨平台支持 macOS、Windows 与 Linux（X11/Wayland/AT-SPI）

## 适用场景

- 用中文语音让电脑代为点击和输入
- 让模型指出界面按钮位置、预演操作步骤
- 将桌面操作能力通过 MCP 接入其他 Agent
- 多屏任务中比较不同屏幕上的信息

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L8: **StarDive** 由 Starixs 基于 Freefall 独立开发，针对 macOS 和 Windows 上的中文语音操作做了优化。你可以用语音或文字让它指出按钮、预演步骤，也可以授权它帮你点击和输入。
> L37: **官方发行版**使用锐识账号登录，按积分计费。**开源自编译版**支持所有登录和使用方式：默认进入「自有密钥 / 本地模型 / 自定义」，可使用全部内置云端厂商的自有 API Key（支持自定义模型 ID 与可选自定义 Base

## 星数曲线

```mermaid
xychart-beta
    title "starixs/StarDive 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 886
    line [49, 87, 283, 539, 708, 810]
```

2026-12-21 49 → 2026-12-26 810（+761）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `93a89801914d` · [字段定义](../../DATASET.md)*
