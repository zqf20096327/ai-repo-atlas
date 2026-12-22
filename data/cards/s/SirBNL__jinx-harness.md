# SirBNL/jinx-harness

⭐ 5 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/SirBNL/jinx-harness) · 个人维护 · 中文 README

**自托管 24/7 Telegram AI agent 运行时，带 32 技能与沙箱工作区**

编译为单一便携 Node.js bundle 的自托管 Telegram agent 运行时，可在 $3 cPanel 共享主机运行，无需 Docker、Redis、Postgres 或 npm install。核心机制包括：32 个领域技能剧本与 GitHub 技能安装器、QuickJS WASM 沙箱内多文件编码工作区、零 token 传感器与 webhook 驱动的主动自治引擎、五级上下文检测与三阶段压缩、按用户按小时的 token 遥测与预算上限、支持 OAuth 2.0 的 MCP 客户端。通过环境变量配置，SQLite 存储，带 fail-closed 安全模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 32 个技能剧本 + GitHub SKILL.md 安装器（含静态安全审计）
- 零 token 传感器（url/rss/json/uptime）与 HMAC webhook 驱动的 24/7 主动自治
- QuickJS WASM 沙箱编码工作区：符号索引、VCS 快照、沙箱测试运行
- 五级上下文检测 + 三阶段渐进压缩 + 每用户小时级 token 遥测

## 适用场景

- 在便宜共享主机上托管一个 24/7 在线的 Telegram AI 助手
- 让 bot 后台监听 RSS/网页/API 变化并主动推送摘要
- 通过 Telegram 对话执行多文件编码、重构与调试任务
- 对接远程 MCP 服务器扩展 agent 工具能力

## 场景标签

`聊天机器人` `AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: **Jinx Harness** is a self-hosted 24/7 autonomous Telegram AI agent runtime compiled into a single portable Node.js
> L71: - **32 Engineered Skills & Official GitHub Skill Installer** — Ships with 32 domain playbooks (covering multi-file 
> L73: - **24/7 Proactive Autonomous Engine** — Runs deterministic, zero-token sensors (`url`, `rss`, `json`, `uptime`) an

## 星数曲线

```mermaid
xychart-beta
    title "SirBNL/jinx-harness 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-21 5 → 2026-12-22 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `8c244b1f0f9d` · [字段定义](../../DATASET.md)*
