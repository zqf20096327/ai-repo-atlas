# coleam00/Archon

⭐ 24,135 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/coleam00/Archon) · [官网](https://archon.diy) · 个人维护

**AI 编码工作流编排工具：用 YAML 固化流程并运行编码代理**

一个面向 AI 编码的 harness/factory 构建工具：用户以 YAML 描述工作流图（节点可为 agent 提示、bash 命令、脚本、循环、人工等待或子工作流），Archon 负责运行，代理在各步骤内提供判断。内置 SDLC 工作流包覆盖从 issue 到合并 PR 的流程，含构建队列、合并队列、审批门与事件日志。自托管运行，默认 SQLite、可选 PostgreSQL。自身不替代编码代理，而是通过各代理的 CLI/SDK 运行 Claude Code、Codex 和 Pi，使用用户已有的账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 26,76 位贡献者
- 涨星:近 1 天 **+9**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 40,858(26 个 release)
- 平台:WINDOWS / MACOS / LINUX / WEB · 协议:MCP

## 能力要点

- YAML 工作流图编排 agent/脚本/人工决策节点
- 审批门、完整事件日志与每次运行的成本记录存于自有数据库
- 插件体系：工作流包、Provider、Forge、Chat 四类，GitHub 作为插件注册表
- 每次运行默认获得独立 git worktree，可多运行并行

## 适用场景

- 把团队的规划-实现-审查-提交流程固化为可重复的工作流
- issue 自动流转到待合并 PR，人工只处理需要决策的事项
- 将非编码流程（内容生产、研究、运维）写成工作流由代理执行

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Archon is a factory builder. You describe how work should get done as YAML workflows, and Archon runs them with AI 
> L27: - **Your agents, your subscriptions.** Archon is not another coding agent. It runs Claude Code, Codex and Pi throug

## 星数曲线

```mermaid
xychart-beta
    title "coleam00/Archon 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 23932 --> 24153
    line [23950, 23955, 23966, 23977, 23980, 23985, 24004, 24015, 24019, 24022, 24027, 24032, 24049, 24055, 24064, 24069, 24071, 24081, 24092, 24096, 24100, 24103, 24111, 24120, 24126, 24135]
```

2026-11-19 23,950 → 2026-12-18 24,135（+185）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7c2c46ce8ec9` · [字段定义](../../DATASET.md)*
