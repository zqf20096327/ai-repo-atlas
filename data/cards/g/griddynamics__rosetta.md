# griddynamics/rosetta

⭐ 386 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/griddynamics/rosetta) · [官网](https://griddynamics.github.io/rosetta/) · 组织维护

**为 AI 编码 agent 提供团队级工程治理与上下文的框架**

Grid Dynamics 开源的工程治理与上下文框架：将团队的共享指令、架构规范、工作流与门控以 Git 版本化方式加载进 AI 编码 agent 的每个会话。核心机制为路线（有序阶段的工作流）、技能（可单独调用的知识点）与门控（agent 须等待用户显式批准句才继续）。以插件形式安装到 Claude Code、Cursor、Copilot、Codex 等既有工具，不引入专有 agent，代码不外传，Apache-2.0 许可。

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

- 路线/技能/门控三类机制组织团队工程规范
- 以插件形式接入 Claude Code、Cursor、Copilot、Codex、Antigravity、OpenCode
- 大型变更有三道人工审批门控，设计/计划先于代码批准
- 全部内容 Git 版本化，可在自有边界内运行

## 适用场景

- 团队统一 AI 编码 agent 的指令与架构约束
- 大型功能开发中要求 agent 在设计、计划、实现各阶段经人工批准
- 为组织定制共享的 agent 技能与工作流

## 场景标签

`提示工程` `工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: That's why we built Rosetta — open-source engineering governance and context for AI coding agents. It's not another
> L22: Rosetta gives your agent a **route**, **tools** and **gates**.
> L49: ```sh

## 星数曲线

```mermaid
xychart-beta
    title "griddynamics/rosetta 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-23", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 381 --> 388
    line [382, 383, 384, 385, 386, 385, 386, 387, 386, 386]
```

2026-12-02 382 → 2026-12-31 386（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `52e9931f15db` · [字段定义](../../DATASET.md)*
