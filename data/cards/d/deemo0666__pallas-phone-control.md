# deemo0666/pallas-phone-control

⭐ 23 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/deemo0666/pallas-phone-control) · [官网](https://pallas-agent.com/features/iphone-app-control) · 个人维护 · 中文 README

**让 AI 操控 iPhone/iPad 应用的 Pallas Agent 可选插件**

Pallas Agent 的可选插件，使 AI 能在 iPhone/iPad 上操作其他已登录应用。安装完全在设备端完成，无需电脑：通过插件市场或离线 ZIP 包导入，由 agent 以 "Set up phone control" 对话式引导完成 VPN 隧道、本地网络授权、Apple 账号签名与开发者模式配对等步骤。使用辅助功能树、OCR 与点击前像素校验控制应用。免费 Apple 账号签名的应用 7 天过期，插件默认每 15 分钟检查并在 48 小时内自动续签。签名器基于 siboot 等 MIT/LGPL 组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 通过辅助功能树、OCR 与点击前像素校验操作手机应用
- 全设备端安装与签名，无需电脑
- 免费 Apple 账号 7 天证书的自动续签（启动及每 15 分钟检查）
- 对话式引导安装，含开发者模式缺失等异常处理流程

## 适用场景

- 让 AI agent 代为操作 iPhone/iPad 上已登录的应用
- 在无电脑条件下完成设备端签名与插件部署
- 管理设备端组件的签名续签与状态检查

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Phone Control is an optional plugin for Pallas Agent. It lets the AI operate other apps on your iPhone or iPad. Setu
> L27: In an on-device chat, say **"Set up phone control"**. The agent checks what is already done, skips those steps, and

## 星数曲线

```mermaid
xychart-beta
    title "deemo0666/pallas-phone-control 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-17", "2026-12-26"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-12-12 22 → 2026-12-26 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0b3ab17012ab` · [字段定义](../../DATASET.md)*
