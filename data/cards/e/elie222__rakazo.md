# elie222/rakazo

⭐ 12,030 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/elie222/rakazo) · [官网](https://rakazo.com) · 个人维护 · 中文 README

**自托管开源 AI 智能体平台：给每个 bot 分配任务与电脑**

开源、自托管的 AI 智能体（bot）平台，自称是 Grok Bot 等多款产品的替代品。每个 bot 拥有独立记忆、例程、应用与一台可观察、可接管的虚拟电脑（浏览器、终端、文件、桌面）；支持群聊协作、定时/邮件/webhook 触发的例程、bot 生成可分享的仪表盘与文档、语音通话、数千应用集成与 MCP。模型由用户自选并使用自己的 API key。通过 Docker Compose 发布镜像安装，或 Node.js 24+/pnpm 从源码运行，提供 Web、Electron 桌面与 iOS/Android 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个 bot 配备独立虚拟电脑（浏览器/终端/桌面），可观看与接管
- 群聊中 @mention 多个 bot 分工协作，支持子代理委派
- 沙箱支持本地 Docker、云端或自有机器（e2b/daytona/railway 等可选）
- 任意模型自选 key，兼容 MCP 与 OpenAPI 工具

## 适用场景

- 在自有服务器上运行持续在线的定时任务型 AI bot
- 让多个 bot 群聊协作完成并互相检查工作
- 让 bot 操作浏览器和终端完成自动化操作
- 用 Gmail/Slack/GitHub/Notion 等应用集成构建个人 AI 助理

## 场景标签

`AI 助手` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L12: Rakazo is an open source, self-hosted alternative to Grok Bot.
> L36: - Any model, with your own keys
> L90: Local Docker computers are on by default. Optional remote providers: `e2b`, `novita`, `daytona`, `createos`, `boat`

## 星数曲线

```mermaid
xychart-beta
    title "elie222/rakazo 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 8840 --> 12320
    line [9130, 9221, 9317, 9399, 9485, 9612, 9789, 9875, 10011, 10111, 10191, 10442, 10759, 10908, 11009, 11104, 11194, 11302, 11528, 11625, 11696, 11755, 11814, 11901, 11942, 12030]
```

2026-11-19 9,130 → 2026-12-18 12,030（+2,900）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `ed9471cd4cfc` · [字段定义](../../DATASET.md)*
