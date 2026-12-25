# deemo0666/pallas-phone-control

⭐ 23 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/deemo0666/pallas-phone-control) · [官网](https://pallas-agent.com/features/iphone-app-control) · 个人维护 · 中文 README

**让 Pallas Agent 在 iPhone/iPad 上操控其他应用的插件**

Pallas Agent（TestFlight）的可选插件，使 AI 通过无障碍树、OCR 与点击前像素校验操控已登录的 iPhone/iPad 应用，全部流程在本机完成，无需电脑。安装走插件市场或离线 ZIP 包，设置由 agent 逐步引导：添加本地 VPN 隧道、开启本地网络访问、Apple ID 签名、开发者模式配对。免费 Apple ID 签名 7 天过期，插件默认自动续签。签名器基于 siboot、idevice、apple-codesign-quick 等开源组件构建。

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

- 通过无障碍树、OCR 与点击前像素校验操控 iOS/iPadOS 应用
- 全程设备本机运行，无需电脑；状态页与签名器仅监听回环地址
- 免费 Apple ID 签名自动续签（默认开启，每 15 分钟检查）
- agent 引导式设置并以计算器测试（37×19）验证安装成功

## 适用场景

- 让 AI 助手代为操作手机上已登录的应用
- 在 iPhone/iPad 上完成无需电脑的签名与配对流程
- 对点击操作做像素级校验以避免误触

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Phone Control is an optional plugin for Pallas Agent. It lets the AI operate other apps on your iPhone or iPad. Setu
> L9: - iOS or iPadOS 27 or later (pairing from the device itself arrived in iOS 27).
> L18: - **Plugin market:** open **Settings → Capabilities → Plugins → Plugin Market**, search for "Phone Control", and ta

## 星数曲线

```mermaid
xychart-beta
    title "deemo0666/pallas-phone-control 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-17", "2026-12-25"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-12-12 22 → 2026-12-25 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d3fdca6fc075` · [字段定义](../../DATASET.md)*
