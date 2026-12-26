# markusleben/ha-nova

⭐ 20 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/markusleben/ha-nova) · [官网](https://hanova.app) · 个人维护

**让 Claude/ChatGPT 等 AI 安全操控 Home Assistant 的桥接工具**

HA NOVA 在 AI 应用与 Home Assistant 之间提供一层安全连接：简单操作（如关灯）即时执行并事后核查，解锁、开门、关警报、删除等高风险变更需用户在本机窗口、NOVA 页面或手机上一键确认。每个设备独立配对（六位/四位码，10 分钟有效），可随时在 NOVA 页面切断。提供安装器一条命令完成配置，支持自动化检查（40+ 规则）、仪表盘构建带回滚、Zigbee/Matter/Z-Wave 设备配对辅助。README 自述项目尚在早期、快速发展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 高风险变更（解锁/开门/删除）需手机或窗口一键确认，拒绝关闭锁的集成等操作
- 自动化检查器覆盖 40+ 规则，找出冲突与永不触发的触发器
- 每个设备独立配对连接，可在 NOVA 页面随时切断
- 支持 Claude Code、Claude Desktop、Codex、OpenCode 等多个客户端

## 适用场景

- 用一句话让 AI 创建并预览 Home Assistant 自动化
- 解锁前门等敏感操作由手机确认后执行
- 检查自动化配置问题、备份与更新准备情况
- 辅助配对 Zigbee/Matter/Z-Wave 新设备并归入房间

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11:  Connect your AI to Home Assistant. Simple things run right away. Other changes show a preview first. Unlocks, open
> L15:  Works with Claude Code · Claude Desktop · Codex · OpenCode · Google Antigravity · Hermes Agent (preview)

## 星数曲线

```mermaid
xychart-beta
    title "markusleben/ha-nova 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-27 20 → 2026-12-26 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a1a5397927b1` · [字段定义](../../DATASET.md)*
