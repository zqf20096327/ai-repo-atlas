# GoldenLoaf24h/browserpaw

⭐ 44 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/GoldenLoaf24h/browserpaw) · [官网](https://chromewebstore.google.com/detail/browserpaw/kdghgnagnmhiajodpddfjelnfcdmdkac) · 个人维护 · 中文 README

**把 AI agent 连接到你现有 Chrome 浏览器会话的本地桥接工具**

由浏览器扩展 + 本地 CLI（Native Messaging）组成，使能运行命令的 agent（如 Codex、Claude Code、Cursor）可操控用户现有的桌面 Chrome/Edge 会话，保留原有配置、登录状态与扩展，无需另装浏览器或迁移数据。机制包括 observe 把 DOM 转为语义视图并结合无障碍树定位元素、canvas 场景支持截图坐标点击、任务页数与域名双重护栏、本地学习的工作流记录，以及 GitHub/YouTube/arXiv 等 23 个只读站点工作流市场。要求 Node.js 22.6+，AGPL-3.0 许可，v5 移除了 v4 的 MCP server/REPL/Jev 服务。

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

- 通过 Native Messaging 桥接扩展与本地 CLI，零云中继
- observe 将 DOM 转为语义视图并结合无障碍树元素定位，截图坐标点击兜底
- 任务页数预算与站点/任务双重域名护栏，最多 64 条主机名黑白名单
- 内置 23 个只读站点工作流市场与本地工作流学习（recipe record/save/validate）

## 适用场景

- 让命令行 agent 操作我已登录的网站而无需重新登录
- 为常用站点录制可复用的浏览器工作流并回放
- 限制 agent 只能访问白名单域名进行自动化任务

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L31: BrowserPaw connects any agent that can run commands, including Codex, Claude Code, and Cursor, to your existing des
> L36: - **Connect the agent you choose.** Shell-capable agents share the same `browserpaw` CLI and Agent Skill. Commands 

## 星数曲线

```mermaid
xychart-beta
    title "GoldenLoaf24h/browserpaw 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-12-09", "2026-12-18"]
    y-axis "stars" 40 --> 45
    line [41, 43, 44, 44]
```

2026-11-19 41 → 2026-12-18 44（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4f8983d9118d` · [字段定义](../../DATASET.md)*
