# vladsh18/claude-freehand

⭐ 7 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/vladsh18/claude-freehand) · 个人维护

**以单个 bash 工具运行 Claude Code 的极简 shell 封装**

一个 CLI 封装器：以约 300 词提示词和唯一 bash 工具启动未经修改的 claude 二进制，替代 Claude Code 默认的数十工具与长提示词配置；提供模型自管上下文交接、计价表（上下文/成本/时间/负载）、独立 worktree 并行 worker、undo 回退，并保留原有登录、slash 命令、CLAUDE.md、skills、hooks 与 MCP 服务器。需 Claude Code 已登录且具备 Opus 权限，macOS/Linux，Python 3.14+，无 pip 依赖。命令默认无审批、无沙箱执行，README 明示这不是安全边界。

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

- 以单 bash 工具启动未修改的 claude，保留订阅登录与 MCP 访问
- 内置 meter 面板：上下文、成本、剩余时间、worker 数、机器负载
- worker 机制在各自 git worktree 中并行运行 `claude-freehand -p` 任务
- undo 命令回退上一轮修改；带 --max-minutes 与 --done 通过条件

## 适用场景

- 在大项目中让 agent 以最小工具集长时间自主完成任务
- 多 agent 场景下并行运行多个任务到各自 worktree
- 对比 Claude Code 默认配置的成本与时长开销

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13:  claude-freehand starts the real claude binary with a short prompt and one tool, bash, which reaches the shell and 
> L16: a shell, a meter, and the rest left to the model. `claude-freehand` brings that to Claude Code without patching it.

## 星数曲线

```mermaid
xychart-beta
    title "vladsh18/claude-freehand 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-19"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-14 6 → 2026-12-19 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `87841ecda8b6` · [字段定义](../../DATASET.md)*
