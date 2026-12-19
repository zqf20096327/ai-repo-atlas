# griddynamics/rosetta

⭐ 385 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/griddynamics/rosetta) · [官网](https://griddynamics.github.io/rosetta/) · 组织维护

**给 AI 编码 agent 的工程治理与上下文框架：统一团队指令与流程**

面向工程团队的开源治理与上下文框架：将团队的共享指令、架构规范、工作流与守门点（gates）以 Git 版本化方式加载进每次 agent 会话，兼容 Claude Code、Cursor、Copilot、Codex 等 MCP 兼容工具。机制上提供三类要素：route（分阶段工作流）、tools（可单独调用的 skills）、gates（需用户显式批准的决策点，'ok' 不算批准）。按任务规模分轻量/完整两条路线，含 15 类请求自动路由；插件安装，每仓库需初始化一次。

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

- route/tools/gates 三要素：工作流、技能与显式审批门
- 共享指令 Git 版本化，可在企业边界内运行
- 轻量/完整双路线，含 15 类请求自动分流
- 提供 MCP 接入与团队定制插件能力

## 适用场景

- 为团队统一 AI 编码 agent 的指令与规范
- 让 agent 遵循团队架构与中间件约定再做改动
- 在大任务中按阶段审批 agent 的计划与产出

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Engineering governance and context for AI coding agents — shared instructions, architecture, standards, workflows, 
> L16: That's why we built Rosetta — open-source engineering governance and context for AI coding agents. It's not another

## 星数曲线

```mermaid
xychart-beta
    title "griddynamics/rosetta 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-19"]
    y-axis "stars" 374 --> 387
    line [375, 377, 379, 380, 381, 382, 383, 384, 385, 386, 385, 385]
```

2026-11-20 375 → 2026-12-19 385（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6d35090f5ed5` · [字段定义](../../DATASET.md)*
