# griddynamics/rosetta

⭐ 386 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/griddynamics/rosetta) · [官网](https://griddynamics.github.io/rosetta/) · 组织维护

**为 AI 编码代理提供团队级工程规范与上下文的治理框架**

面向已在用 Claude Code、Cursor、Copilot、Codex 等 MCP 兼容编码代理的团队，把共享的工程指令、架构约定、工作流与门禁装入每次会话，全部内容以 Git 版本管理、可在自有边界内运行。核心机制分三层：Route（按任务规模选择轻量或完整工作流）、Tools（可单独调用的技能）、Gates（代理停下来等用户明确批准语句，"ok" 不算批准）。以插件形式安装，含 fifteen 种请求类型的路由器，不向外部服务器传输代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Route/Tools/Gates 三层机制：工作流、技能与审批门禁
- 兼容 Claude Code、Cursor、Copilot、Codex 等 MCP 兼容代理
- 按任务规模自动选择轻量或完整路线，三处独立审批门禁
- 全部指令以 Git 版本管理，代码不出本地边界

## 适用场景

- 团队统一管理散落在个人 prompt 里的工程规范
- 让编码代理在改代码前先读架构约定并提交计划审批
- 为新仓库初始化共享工作流并按任务匹配合适技能

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L16: That's why we built Rosetta — open-source engineering governance and context for AI coding agents. It's not another
> L24: Rosetta gives your agent a **route**, **tools** and **gates**.

## 星数曲线

```mermaid
xychart-beta
    title "griddynamics/rosetta 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-23", "2026-12-24"]
    y-axis "stars" 379 --> 387
    line [380, 381, 382, 383, 384, 385, 386, 385, 386, 386]
```

2026-11-25 380 → 2026-12-24 386（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `74c1996c58bf` · [字段定义](../../DATASET.md)*
