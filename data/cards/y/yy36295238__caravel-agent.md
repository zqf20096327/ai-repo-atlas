# yy36295238/caravel-agent

⭐ 41 · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/yy36295238/caravel-agent) · [官网](https://www.caravelai.top/) · 组织维护 · 中文 README

**本地优先工作台：并行管理多个 AI 编码 Agent**

面向开发者的本地优先工作台，将项目、任务、Agent 会话与代码验收集中管理：为不同项目创建任务并选择 Agent 并行执行，集中查看执行状态与授权请求，审查代码 Diff 后合并或推送分支。技术上经 Tauri 命令层进入 Rust 任务核心，通过 ACP、Codex App Server 或 CLI/JSONL 三类通路驱动本机 Agent CLI。提供 macOS/Windows/Linux 安装包，任务与会话保存在本机，源码私有，仓库仅分发安装包与版本记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多项目并行派发任务并集中跟进状态与授权
- 支持 Claude Code、Codex、OpenCode、Grok 等 Agent CLI 接入
- 代码 Diff 审查、验收后合并或推送独立分支
- 任务与会话保存在本机，基于 Tauri + Rust 任务核心

## 适用场景

- 同时推进多个项目的编码任务，不用逐个终端切换 Agent CLI
- 集中查看各 Agent 的执行进度并按需确认权限或调整方向
- 审查 Agent 生成的代码改动后统一验收合并

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: 本地优先的多 AI 编码 Agent 工作台，把项目、任务、会话和代码验收放在一起。
> L9: **Claude Code · Codex · OpenCode · Pi · Grok · TRAE · Antigravity**
> L54: 下图逐步演示一次任务如何从界面进入 Rust 任务核心，经 ACP、Codex App Server 或 CLI/JSONL 驱动本机 Agent，再统一落库并推送回界面；也展示了日程、飞书和手机端等其他入口。

## 星数曲线

```mermaid
xychart-beta
    title "yy36295238/caravel-agent 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-24", "2027-01-02"]
    y-axis "stars" 38 --> 42
    line [39, 40, 41, 41]
```

2026-12-04 39 → 2027-01-02 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f44518f6ff84` · [字段定义](../../DATASET.md)*
