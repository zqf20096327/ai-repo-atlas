# wilbeibi/catchup

⭐ 95 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/wilbeibi/catchup) · [官网](https://catchup.pages.dev/) · 个人维护

**跨编码 Agent 的会话上下文交接 CLI 工具**

本地优先的开源命令行工具（MIT），用于在不同编码 Agent 之间交接会话：读取本地会话记录并转为 Markdown，通过 `catchup fork --into` 在同一或另一个 Agent 中恢复工作，无需重新描述任务；支持按关键词搜索历史会话、列出会话及其 fork 关系，并可输出供 Agent 读取的详细记录。支持的 Agent 包括 Claude Code、Codex、Cursor、Cline、Amp 等；部分 Agent 存在工具调用记录缺失、无法原生启动等限制。提供 Homebrew 安装与 Windows 二进制发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 Agent 会话交接：`fork --into` 用转录种子启动另一个 Agent
- 按关键词跨项目、跨 Agent 搜索会话并按 ID 打开
- 读取本地会话生成人类可读 Markdown，默认剥离推理痕迹，`--show tools` 可含工具调用
- 读取单个代理，仅限同一时间；fork 之外的只读操作

## 适用场景

- Claude Code 用量触顶后一条命令把会话交给 Codex 继续
- 中途切换开发工具时免于重新解释整个任务
- 翻找并恢复较早的历史会话
- 需要生成发生了什么的干净记录存档

## 场景标签

 · 领域:开发者工具/AI 编码生态

## 证据(README 行号)

> L7: `catchup` is a local-first CLI for cross-agent session handoff: move a coding session from Claude Code to Codex, Cur
> L11: Works with **Claude Code**, **Codex**, **Copilot CLI**, **Cursor**, **Cline**, **Antigravity**, **OpenCode**, **Pi 
> L44: ## Usage

## 星数曲线

```mermaid
xychart-beta
    title "wilbeibi/catchup 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 84 --> 96
    line [85, 86, 87, 88, 92, 93, 95, 95]
```

2026-12-02 85 → 2026-12-31 95（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `04ecf14766fd` · [字段定义](../../DATASET.md)*
