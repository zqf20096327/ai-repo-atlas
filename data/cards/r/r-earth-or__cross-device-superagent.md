# r-earth-or/cross-device-superagent

⭐ 4 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/r-earth-or/cross-device-superagent) · 个人维护 · 中文 README

**自托管中心：一句话跨设备调度 Claude Code 与 Codex 会话**

以中心-Worker 架构连接多台设备的自托管工具：中心为 Node.js 服务（内嵌 Pi Agent SDK，SQLite 持久化），各设备运行约 1 MB 的单文件 JS Worker，经 WebSocket 单向出站连接。用户在手机/浏览器/CLI 发指令后，主 Agent 依据自动沉淀的项目摘要路由任务到原设备、原目录、原会话，支持 Codex 实现 + Claude Code 审查的多 harness 接力、夜间只读复盘的「做梦」Agent 与可回滚日志。前置需 Docker、边缘设备 Node.js 24+ 及已登录的 claude/codex。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自动学习设备上的项目与会话，按原目录、原会话路由任务
- 多 harness 接力协作（如 Codex 实现 + Claude Code code review）
- 被介入会话自动回报，直接本地聊天仍同步，凌晨定时只读复盘更新长期记忆
- Web 工作台浏览文件树并穿透预览开发服务页面

## 适用场景

- 在手机上给家里台式机的 Codex 派修复任务并回传结果
- 让多台机器上的 Claude Code / Codex 接力完成编码与审查
- 复用各设备已有的 CLAUDE.md / AGENTS.md / Skills / MCP 上下文

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L94: - **中心**（本仓库）：Node.js 服务，内嵌 Pi Agent SDK，负责主 Agent 路由、任务 watcher、项目摘要、夜间做梦和状态持久化（SQLite + 文件）。
> L95: - **Worker**：约 1 MB 的纯 JavaScript 单文件 ES 模块，由各设备自带 Node.js 24+ 运行，主动通过 WebSocket 单向出站连接中心。
> L114: - **Harness**：已支持 Claude Code、Codex。

## 星数曲线

```mermaid
xychart-beta
    title "r-earth-or/cross-device-superagent 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 6
    line [5, 4, 4]
```

2026-12-21 5 → 2026-12-31 4（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6b882c19b565` · [字段定义](../../DATASET.md)*
