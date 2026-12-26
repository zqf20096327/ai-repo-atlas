# ManiraM-1/spacejump

⭐ 36 · Kotlin · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/ManiraM-1/spacejump) · [官网](https://github.com/ManiraM-1/spacejump/releases/latest) · 个人维护

**语音操控 Android 手机的 AI agent：一句话自动点击输入**

面向 Android 11+ 手机的语音驱动 agent 应用：用户说出需求后，应用通过 Accessibility 权限读取屏幕并执行点击、输入、滚动等操作，覆盖跨应用任务。模型经由 OpenRouter 接入，默认配置 deepseek 主模型与 OpenAI 备份模型，按用量向 OpenRouter 付费。支持英语与泰卢固语自动切换、即时命令（不经 AI 直接执行）、可打断与纠错；安装方式为 Releases 页下载 APK，密钥用 Android Keystore 加密存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音驱动跨应用操作：读屏后自动点击、输入、滚动
- 模型经 OpenRouter 接入，可自选任意支持图像的模型 ID
- 即时命令跳过 AI 直接执行，支持英语/泰卢固语自动切换
- 支持打断、纠错与离线语音包的本地即时命令

## 适用场景

- 一句话让手机代发消息、开启导航或分屏
- 在不方便用手时语音控制手机完成操作
- 以泰卢固语等母语语音操控应用

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: SpaceJump is a voice-driven AI agent that operates your Android phone in real time. Tap
> L66: OpenRouter, a service that gives one account access to many models.
> L99: SpaceJump uses Android's **Accessibility** permission to read what's on the screen and to tap

## 星数曲线

```mermaid
xychart-beta
    title "ManiraM-1/spacejump 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 18 --> 37
    line [19, 25, 32, 34, 36]
```

2026-12-21 19 → 2026-12-26 36（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `493f53e42aff` · [字段定义](../../DATASET.md)*
