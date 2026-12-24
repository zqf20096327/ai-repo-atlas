# zwolf25/tokenminning

⭐ 38 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/zwolf25/tokenminning) · [官网](https://medium.com/@zwolf25) · 个人维护

**面向 AI 系统的上下文工程方法论与配套审计工具集**

提出 tokenminning 上下文工程哲学：不是压缩 token，而是让正确的上下文在正确时机进入模型。以 7 条原则和 13 种技术（Stub Pattern、Grep-before-read、Escalation Ladder、Compaction 等）组织，附三层升级阶梯（本地缓存→stub→按需读取）。附带 stdlib Python 审计工具（如 claude-md-lint），只读不写，无需 API key；给出案例研究与带证据分级的量化结果表。主要面向 Claude Code 与 CLAUDE.md 配置场景。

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

## 能力要点

- 7 条原则与 13 种上下文工程技术，含 Escalation Ladder 三级读取策略
- claude-md-lint 等零依赖 Python 审计工具，只读、无需 API key
- 案例研究附 Method/Reproduce 框与 measured/estimated/single run/illustrative 证据分级
- 技术指南覆盖 CLAUDE.md、MCP 范围控制、记忆系统、RAG 流水线等

## 适用场景

- 为 Claude Code 精简 CLAUDE.md 常驻上下文
- 审计 agent 技能栈中每会话加载但从未使用的能力
- 降低长会话与 wiki 流水线的 token 成本

## 场景标签

`提示工程` `教程课程` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Maximize intelligence per token
> L66: # Audit a demo CLAUDE.md stack (stdlib Python, read-only, never writes)
> L157: |Claude Code & `CLAUDE.md`|Keep config focused; retrieve on demand|

## 星数曲线

```mermaid
xychart-beta
    title "zwolf25/tokenminning 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-09", "2026-12-24"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-11-25 36 → 2026-12-24 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `fc4566ca4ed3` · [字段定义](../../DATASET.md)*
