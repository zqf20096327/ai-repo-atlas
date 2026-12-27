# OpenDataBox/OpenCook

⭐ 34 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/OpenDataBox/OpenCook) · [官网](https://code4db.github.io/hi-opencook/) · 组织维护

**为编码 agent 提供项目级个性化层：技能、记忆与自纠流程**

OpenCook 是包裹现有编码 agent 的个性化层，提供三个项目本地原语：Recipes（步骤式领域指南）、Rules（约束文件）与 4 层记忆栈（Working/Episodic/Project/Long-Term）。运行固定的 Plan→Code→Test 流水线，由 CodeAgent、PlanAgent、TestAgent 三个子代理协作，迭代至补丁编译且测试通过，每次运行输出 diff、轨迹记录与结构化报告。通过 git clone 源码安装，需 Python 3.10+ 与 LLM API key，内置 SQLite/PostgreSQL/DuckDB 内置函数实现的配方库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Recipes/Rules/Memory 三原语的项目级注入机制
- Plan→Code→Test 自纠循环，三个子代理各角色可用不同模型与供应商
- 4 层持久记忆栈跨会话保留项目知识
- 兼容 Claude Code、Codex、OpenCode、TRAE 等多种 agent 接入路径

## 适用场景

- 在数据库内核等代码库中注入符合内部约定的功能补丁
- 为长期编码会话保留项目决策与发现记录
- 让任意编码 agent 按项目规范生成可合并的补丁

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L36: **OpenCook is the missing layer.** It wraps any coding agent with three project-local primitives:
> L219: **Supports any LLM provider**
> L229: |Ollama|Any local model (fully offline)|

## 星数曲线

```mermaid
xychart-beta
    title "OpenDataBox/OpenCook 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-15", "2026-12-26", "2026-12-27"]
    y-axis "stars" 29 --> 35
    line [31, 30, 33, 34, 34]
```

2026-11-28 31 → 2026-12-27 34（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ca3e53fb6b0c` · [字段定义](../../DATASET.md)*
