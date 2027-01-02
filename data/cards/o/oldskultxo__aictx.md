# oldskultxo/aictx

⭐ 67 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/oldskultxo/aictx) · [官网](https://aictx.org) · 个人维护

**给 AI 编码代理做任务协调与决策共享的本地 CLI**

AICTX 是面向多 AI 编码代理并行的协调层：通过文件预留（team claim 冲突时报错并指出持有者）、任务交接（handoff 携带决策与摘要）、决策记录（decision 关联 Git 路径、理由与回归测试）和本地任务数据库，让 Codex/Claude Code/Copilot 之间能恢复上下文而不互相覆盖工作。本体不做模型调用、无运行时依赖，全部数据本地存放于 Git info/exclude 与 .aictx-decisions/；预留机制是协作式的，shell 直接写入可绕过。以 PyPI 包分发，要求 Python 3.11+ 与 Git，支持 CLI 与 MCP 接入。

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

- 文件预留机制：单 checkout 阻止重叠编辑，跨 worktree 给出集成警告
- handoff 交接返回已记录的决策与下一步
- decision 记录将 Git 路径关联到理由与回归测试并可运行 pytest 校验
- CLI 与 MCP 双接入方式，无运行时依赖、无模型调用

## 适用场景

- 多个 AI 编码代理并行修改同一仓库时避免互相覆盖
- 会话用量耗尽后让另一个代理恢复之前任务的决策与进度
- 把改动的理由和对应回归测试沉淀进代码仓库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: **Local CLI and MCP · Python 3.11+ · No runtime dependencies or model calls by AICTX**
> L43: In your own trusted Git project, run `aictx setup` once. New integration files stay local using Git info/exclude. C

## 星数曲线

```mermaid
xychart-beta
    title "oldskultxo/aictx 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 57 --> 68
    line [59, 58, 63, 65, 67, 67]
```

2026-12-04 59 → 2027-01-02 67（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b9d25f915005` · [字段定义](../../DATASET.md)*
