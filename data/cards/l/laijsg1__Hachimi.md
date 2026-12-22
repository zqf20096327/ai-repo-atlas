# laijsg1/Hachimi

⭐ 6 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/laijsg1/Hachimi) · [官网](https://hachimi-agent.com) · 个人维护 · 中文 README

**自托管的 24/7 个人 AI 助手与 agent 工作台**

基于 Antigravity CLI (agy) 与 Gemini 的自托管个人 AI 助手：单一主对话下调度后台任务线程、定时例程与提醒，通过加密 Vault 与沙箱执行（macOS Seatbelt / Linux AppArmor+nftables）隔离敏感操作，不可逆外部动作需显式确认。提供 macOS（Tauri）、iOS（Capacitor）与 Web 客户端，支持部署在本地 Mac 或 Ubuntu/Debian VPS，内置浏览器 screencast 与 noVNC 云桌面供人工接管登录验证等交互。另提供双语界面与 hachimi-deploy 部署技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一主对话下调度多个隔离后台任务线程并跟踪进度
- Cron 定时、一次性提醒、零 token 心跳预检等主动例程
- 沙箱执行与加密 Vault，不可逆动作需显式确认
- 内置浏览器 screencast 或 noVNC 云桌面支持人工接管

## 适用场景

- 让 AI 助手在后台持续处理个人任务并定时汇报
- 需要登录/2FA 的网页流程由人工实时接管完成
- 在自有 VPS 上以加密与沙箱方式运行个人助理服务

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Hachimi is a self-hosted personal AI assistant and agent workbench powered by
> L10: background tasks, manages isolated task threads, runs scheduled routines and
> L30: - **Sandboxed execution & secret isolation**: Uses macOS Seatbelt or Linux

## 星数曲线

```mermaid
xychart-beta
    title "laijsg1/Hachimi 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 2 --> 7
    line [3, 4, 6, 6]
```

2026-12-17 3 → 2026-12-22 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `cae637fe27de` · [字段定义](../../DATASET.md)*
