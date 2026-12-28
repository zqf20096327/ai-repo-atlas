# termdock/termdock-issues

⭐ 162 · Shell · 推送 2026-12-25 · [GitHub](https://github.com/termdock/termdock-issues) · [官网](https://termdock.com) · 组织维护 · 中文 README

**macOS/Windows 上的 AI 终端桌面应用：并排运行多个 AI CLI 代理**

将终端模拟器、AI agent 会话、远程工作区和 Git 审查合并到一个桌面应用中。用户自带已安装的 AI CLI（Claude Code、Codex、Antigravity CLI、OpenCode、GitLab Duo 等）与账户，模型订阅另付。关键机制包括：agent 间任务移交的 Workstream 面板、本地 HTTP Terminal API（SSE 流式输出）、Rust 代码图 MCP 服务器做 diff 影响分析、后台服务保持终端会话在应用退出后继续运行、手机浏览器远程访问终端。应用本体在私有仓库开发，此仓库用于发布与 issue。2.0 计划从 Electron 迁移到 Rust 原生应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在一个窗口并排运行 Claude Code、Codex、Antigravity CLI 等多个 AI agent
- 代码图 + diff 影响分析，追踪 agent 改动影响的调用方
- 本地/对等终端由后台服务持有，应用退出或更新后继续运行
- LAN Peer Remote 与 SSH 远程工作区，支持手机浏览器访问终端

## 适用场景

- 同时运行多个 AI CLI 协作完成同一项目的编码与审查
- 在提交前检查 agent 修改的代码影响范围
- 从手机浏览器查看和操控家里电脑上的终端任务
- 统一管理本地与远程机器上的开发工作区

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L32: Termdock combines a terminal emulator, AI agent sessions, remote workspaces, and Git review in one desktop app. Use
> L104: Run supported agents such as **Claude Code, Codex, Antigravity CLI (agy), OpenCode, and GitLab Duo** in managed te
> L107: - **Terminal API** — a local HTTP API for agents and scripts: create, control, and read terminal sessions (includi

## 星数曲线

```mermaid
xychart-beta
    title "termdock/termdock-issues 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-07", "2026-12-27", "2026-12-28"]
    y-axis "stars" 159 --> 163
    line [160, 161, 162, 162]
```

2026-11-29 160 → 2026-12-28 162（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6e90fd30a209` · [字段定义](../../DATASET.md)*
