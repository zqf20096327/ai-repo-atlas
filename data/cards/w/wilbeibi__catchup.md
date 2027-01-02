# wilbeibi/catchup

⭐ 96 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/wilbeibi/catchup) · [官网](https://catchup.pages.dev/) · 个人维护

**编码 Agent 会话交接 CLI：跨工具迁移并续接工作**

本地优先的命令行工具，读取 Claude Code、Codex、Cursor、Cline 等 13 个编码 Agent 的本地会话记录，转换为 Markdown，并通过 fork 命令在同一或不同 Agent 中续接会话，无需重新交代任务背景。支持按关键词跨项目搜索历史会话、配额用尽前的交接提示、保留失败工具调用的详细转写。MIT 许可，无账号、无托管服务；部分 Agent（如 Amp、Grok Bot）只读转写而不能作为交互式启动目标。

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

- 跨 Agent 会话交接：fork --into 将转写种子注入另一 Agent
- 关键词搜索跨项目、跨 Agent 的历史会话
- Devin 网页会话经 API 导入，密钥仅发送至 api.devin.ai 不存储
- 读操作只读，仅 fork 写入；配额可见性状态栏提示

## 适用场景

- Agent 用量配额触顶时，把会话交给另一个工具继续
- 中途切换编码工具，不想重新解释任务背景
- 按关键词找回并续接几周前的旧会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: `catchup` is a local-first CLI for cross-agent session handoff: move a coding session from Claude Code to Codex, Cur
> L11: Works with **Claude Code**, **Codex**, **Copilot CLI**, **Cursor**, **Cline**, **Antigravity**, **OpenCode**, **Pi 

## 星数曲线

```mermaid
xychart-beta
    title "wilbeibi/catchup 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-24", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 84 --> 97
    line [85, 86, 87, 88, 92, 93, 95, 96, 96]
```

2026-12-04 85 → 2027-01-02 96（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `75f2faa0d2f9` · [字段定义](../../DATASET.md)*
