# ayush-goyal/otoni

⭐ 3 · Swift · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ayush-goyal/otoni) · [官网](https://otoni.app) · 个人维护

**用 iPhone 语音远程指挥 OpenAI agent 操作 Mac 完成任务**

Otoni 由 iOS/iPadOS 客户端与 Mac 宿主组成：用户在手机上说话，OpenAI 的 Skydive agent 在 Mac 上执行点击、输入、切换应用等操作直至完成；手机端提供 Mac 的实时画面与一键停止。连接支持同一 Wi-Fi、Tailscale 或加密中继（Cloudflare Worker 实现），端到端加密，通过 iCloud 或 QR 配对。要求 macOS 26 与 iOS/iPadOS 26；托管 beta 需邀请，源码构建默认无签名且不带中继。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- iPhone 语音输入驱动 Skydive 在 Mac 上执行点击、输入与应用切换
- 手机端实时查看 Mac 画面并可一键停止操作
- 支持同 Wi-Fi、Tailscale 或自部署加密中继，端到端加密
- MIT 许可开源，含配对加密与 WebRTC 协议包 OtoniKit

## 适用场景

- 人在外时用手机语音让家里/办公室的 Mac 代办操作
- 远程让 Mac 打开应用、填写表单如订票
- 自部署中继以私有方式连接手机与 Mac

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L7: Say what you need on your iPhone. Skydive by OpenAI takes over your Mac, clicking, typing and switching apps until i
> L21: - **Your Mac moves.** Skydive by OpenAI opens apps, clicks and types for you.

## 星数曲线

```mermaid
xychart-beta
    title "ayush-goyal/otoni 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `bb552750bd1c` · [字段定义](../../DATASET.md)*
