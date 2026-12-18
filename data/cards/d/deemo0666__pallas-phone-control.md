# deemo0666/pallas-phone-control

⭐ 23 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/deemo0666/pallas-phone-control) · [官网](https://pallas-agent.com/features/iphone-app-control) · 个人维护 · 中文 README

**让 Pallas Agent 在 iPhone/iPad 上操作其他应用的插件**

Pallas Agent（TestFlight）的可选插件，让 AI 通过无障碍树、OCR 与点击前像素校验操作已登录的 iPhone/iPad 应用。安装完全在设备上完成：经插件市场或离线 ZIP 导入，配置含 VPN 本地隧道、局域网权限、Apple ID 签名与开发者模式配对。免费 Apple ID 签名的应用 7 天过期，插件默认开启每 15 分钟检查的自动续签。签名器基于 siboot 等 MIT/LGPL 组件，状态页与签名器仅监听本机回环地址。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过无障碍树、OCR 与点击前像素校验操作设备上的应用
- 设备端自包含安装，无需电脑，含内置 Linux shell 运行环境
- 免费 Apple ID 签名 7 天过期后自动续签（最长 48 小时窗口）
- 签名器校验 runner 的固定 SHA-256 与描述文件后才安装

## 适用场景

- 让 AI 代为操作手机上已登录的应用
- 在 iPad 上以对话方式完成跨应用的自动化操作
- 无需电脑在设备上完成签名与配对的移动端自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Phone Control is an optional plugin for Pallas Agent. It lets the AI operate other apps on your iPhone or iPad. Setu
> L25: In an on-device chat, say **"Set up phone control"**. The agent checks what is already done, skips those steps, and

## 星数曲线

```mermaid
xychart-beta
    title "deemo0666/pallas-phone-control 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-17", "2026-12-18"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-12-12 22 → 2026-12-18 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `0b9cdd801e23` · [字段定义](../../DATASET.md)*
