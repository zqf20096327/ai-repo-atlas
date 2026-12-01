# greenfield-inc/Pane

⭐ 696 · TypeScript · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/greenfield-inc/Pane) · [官网](https://runpane.com/) · 组织维护

**给开发者的终端优先 AI 编码 agent 并行管理器**

以终端为核心的开源 AI agent 管理器，运行于 macOS/Windows/Linux，可在终端中直接承载任意 CLI 编码 agent（Claude Code、Codex、Cursor Agent、Aider 等），无需插件或 SDK 集成。核心机制包括：自动创建与清理 git worktree 实现并行会话隔离、每 pane 独立端口段、审批队列（MCP notify 工具）、secrets 托管、可自托管的 Remote Pane 支持从桌面或手机浏览器控制远程机器，并提供 runpane CLI 供 agent 自行调用。以安装包、npm/pnpm/pipx 一步运行及源码构建方式分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 无关（agent agnostic）：任何可在终端运行的 CLI agent 即可使用，零集成
- git worktree 自动化：创建/删除会话即创建/清理 worktree，并支持快捷 rebase
- Remote Pane 自托管远程机，可从桌面或手机浏览器管理与审批
- runpane CLI 与 MCP 工具使 agent 可操作 Pane（创建 repo、开 pane、请求密钥）

## 适用场景

- 同时并行运行多个编码 agent 处理不同任务
- 在手机上远程查看和审批 agent 的操作请求
- 批量管理 git worktree 并行开发流程
- 定时任务方式运行 agent 做夜间 bug 扫描

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Run any coding agent, on any OS, from desktop or phone.
> L71: Pane manages AI coding agents without replacing them. If it runs in a terminal, it runs in Pane — instantly, with z

## 星数曲线

```mermaid
xychart-beta
    title "greenfield-inc/Pane 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 569 --> 707
    line [584, 586, 591, 595, 596, 580, 607, 614, 616, 620, 626, 628, 630, 657, 661, 662, 667, 669, 668, 671, 677, 681, 684, 686, 689, 696, 696]
```

2026-10-29 584 → 2026-12-01 696（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8675a4cf0013` · [字段定义](../../DATASET.md)*
