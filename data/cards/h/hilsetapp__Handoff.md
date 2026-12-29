# hilsetapp/Handoff

⭐ 13 · TypeScript · MIT · 推送 2026-11-04 · [GitHub](https://github.com/hilsetapp/Handoff) · 个人维护

**为 AI 编码工具维护会话状态快照的 CLI**

Handoff 是一个 npm 全局安装的命令行工具，将项目决策、已排除方案、测试状态、下一步事项保存在 .handoff/HANDOFF.md 单个 Markdown 快照中。handoff save 从 git 状态、用户笔记与测试结果生成快照，handoff sync 可向 AGENTS.md、claude、cursor、copilot、gemini 等指令文件写入指针，任何能读 Markdown 的编码工具都可使用。快照为 JSON+Markdown 纯文件，可提交共享或本地保留；不含遥测，仅两个依赖，不存储本地补丁内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- handoff save 从 git 状态 + 笔记 + 测试结果生成结构化快照
- handoff sync 向 AGENTS.md/CLAUDE.md 等指令文件写入指针
- handoff diff 比较提交、工作树路径与笔记变化
- 零遥测，仅 commander 与 picocolors 两个依赖

## 适用场景

- 在 Cursor、Claude Code、Copilot 之间切换任务时传递上下文
- 新会话开始时让编码代理读取上次会话的决策与失败方案
- 团队通过 git 提交共享项目会话状态

## 场景标签

 · 领域:开发者工具/AI 编码工作流

## 证据(README 行号)

> L32: AGENTS.md is useful for stable project instructions. I use Handoff for changing session state: decisions, failed ap
> L36: I built `handoff` to maintain `.handoff/HANDOFF.md`, a structured Markdown snapshot of the working state. One comma
> L45: I use them for different kinds of context. `handoff sync` adds the Handoff pointer to supported instruction files.

## 星数曲线

```mermaid
xychart-beta
    title "hilsetapp/Handoff 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-29"]
    y-axis "stars" 12 --> 15
    line [14, 13, 13]
```

2026-11-30 14 → 2026-12-29 13（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `659c80c90bc0` · [字段定义](../../DATASET.md)*
