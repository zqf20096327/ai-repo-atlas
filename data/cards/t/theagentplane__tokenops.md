# theagentplane/tokenops

⭐ 86 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/theagentplane/tokenops) · [官网](https://tokenops.theagentplane.org) · 个人维护

**为九个编码 agent 提供运行级 token 预算管控与用量诊断**

TokenOps 以 Python 包和 agent 插件形式提供 token 治理能力：为一次 agent 运行设定单一预算，在每次模型调用前检查并在超支时抛出 Halt；预算可通过控制面跨进程共享。内置十条策略（spend cap、output trim、loop guard 等）。doctor 命令读取本地会话日志，指出哪些提示词消耗额度及可采取的改法，并以插件形式装进 Claude Code、Codex、Gemini CLI 等九个编码 agent；saver 模式支持 A/B 量化节省。要求 Python 3.10+（插件 3.9+），数据仅留在本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- run 级单一预算，每次模型调用前强制检查，超支抛 Halt
- doctor 命令分析本地会话日志，定位高消耗提示词并给出改法
- saver 模式含 resume guard、RTK、output trim、loop guard 等，支持 A/B 评估
- 以插件接入 Claude Code、Codex、Copilot、Gemini CLI、Cursor、Qwen Code 等九个 agent

## 适用场景

- 给长任务 agent 设整体花费上限，防止失控账单
- 排查 Claude Code 额度为什么很快用完
- 量化各项省费措施实际省了多少钱

## 场景标签

`Agent 框架` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L40: cheap steps that quietly add up to a surprisingly large bill. TokenOps sets
> L86: `wrap_complete` checks the budget before each call and raises `Halt` when the
> L172: TokenOps runs inside nine coding agents. Each plugin reads only local logs, needs Python 3.9+ on

## 星数曲线

```mermaid
xychart-beta
    title "theagentplane/tokenops 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-24", "2026-12-25"]
    y-axis "stars" 83 --> 87
    line [84, 85, 86, 86]
```

2026-11-26 84 → 2026-12-25 86（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `82c7eff58ef4` · [字段定义](../../DATASET.md)*
