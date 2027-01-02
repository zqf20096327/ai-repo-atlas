# DaniyalMughal1/moonlid

⭐ 36 · Swift · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/DaniyalMughal1/moonlid) · 个人维护

**从 iPhone 观看、对话和停止 Mac 上编码 agent 的远程控制**

Moonlid 由 Mac 端与 iPhone 端应用组成，通过屏幕镜像与远程输入让用户在 iPhone 上查看并控制 Mac，提供触控、键盘、按住说话（经 AirPods 与 BlackHole 音频路由）与 agent 提醒等功能。仅以源码形式分发，需 Apple silicon Mac（macOS 14+）、iOS 16.4+ iPhone、Xcode 与 XcodeGen 从源码构建；免费签名证书下的 iPhone 应用每七天需重新签名。远离 Wi-Fi 时需自备 Tailscale 或自建 relay，项目本身不托管。为 MeowDisplay 的 GPL-3.0 fork。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- iPhone 镜像与远程控制 Mac 桌面（触控、键盘、按住说话）
- agent 提醒：Claude Code 需要确认或完成时在 iPhone 上发出提示
- 通过 Skydive/ChatGPT 或本地 Ollama 模型预览 agent 操作
- 支持合盖运行（Availability/Extend）与 Tailscale 远程访问

## 适用场景

- 离开电脑时用 iPhone 查看并干预 Mac 上运行的编码 agent
- 通过语音经 AirPods 向 Mac 上的 agent 下达指令
- Mac 合盖运行 agent 任务时在 iPhone 上监控窗口

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4:  See your Mac on your iPhone. Hold Talk and use your AirPods to control it.
> L12:  Touch and the keyboard work on their own. Talk needs OpenAI's Skydive and a one-time microphone setup on your Mac.
> L73: In Moonlid on the Mac, open **Settings → System**, turn on **Alert my iPhone when an agent needs me**, and choose *

## 星数曲线

```mermaid
xychart-beta
    title "DaniyalMughal1/moonlid 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-28", "2027-01-02"]
    y-axis "stars" 27 --> 37
    line [28, 31, 33, 34, 33, 34, 36, 36]
```

2026-12-18 28 → 2027-01-02 36（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b6ec951270d9` · [字段定义](../../DATASET.md)*
