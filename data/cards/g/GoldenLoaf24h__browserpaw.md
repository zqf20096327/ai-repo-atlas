# GoldenLoaf24h/browserpaw

⭐ 46 · TypeScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/GoldenLoaf24h/browserpaw) · [官网](https://chromewebstore.google.com/detail/browserpaw/kdghgnagnmhiajodpddfjelnfcdmdkac) · 个人维护 · 中文 README

**把 AI agent 接入现有 Chrome/Edge 浏览器的本地桥接扩展与 CLI**

BrowserPaw 由浏览器扩展与本地 CLI 组成，通过 Native Messaging 把用户已有的桌面浏览器（Chrome/Edge/Chromium）会话——包括登录态与插件——提供给能执行命令的 AI agent（Codex、Claude Code、Cursor 等）。核心机制包括把 DOM 转为语义视图的 observe 命令、截图坐标操作兜底、任务页数与域名的双向护栏、本地工作流录制与学习，以及默认脱敏的网络诊断。需 Node.js 22.6+，采用 AGPL-3.0 许可，v5 移除了此前的 MCP server、REPL 与 Jev 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过扩展 + 本地 CLI 让任意可执行命令的 agent 控制现有浏览器会话
- observe 语义化 DOM 视图，辅以无障碍树信息；canvas 等场景回退到截图坐标操作
- 任务级页数预算（1-32，默认 8）与最多 64 个主机名的允许/阻止列表护栏
- 内置 23 个只读站点工作流市场，支持本地工作流录制与学习

## 适用场景

- 让 agent 在已登录的浏览器里操作 GitHub、YouTube、arXiv 等站点
- 为已有浏览器配置的日常任务录制可重复的站点工作流
- 在本地护栏约束下执行有界的多页面浏览任务

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L29:  Local-first Chrome &amp; Edge bridge over Native Messaging · Zero cloud relay · Screenshots show illustrative demo
> L31: BrowserPaw connects any agent that can run commands, including Codex, Claude Code, and Cursor, to your existing des

## 星数曲线

```mermaid
xychart-beta
    title "GoldenLoaf24h/browserpaw 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-09", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 40 --> 47
    line [41, 43, 44, 45, 46, 46]
```

2026-11-23 41 → 2026-12-22 46（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e00d74ee7462` · [字段定义](../../DATASET.md)*
