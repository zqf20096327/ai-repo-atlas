# griddynamics/rosetta

⭐ 385 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/griddynamics/rosetta) · [官网](https://griddynamics.github.io/rosetta/) · 组织维护

**为 AI 编码代理注入团队共享指令与治理流程的指令层**

Rosetta 是面向 AI 编码代理的开源工程治理与上下文层：将团队的共享指令、架构约定、标准与工作流在每个会话中加载，配合 Claude Code、Cursor、Copilot、Codex 等 MCP 兼容工具使用。核心机制为 route（按任务规模选择带审批门的工作流）、tools（可被阶段调用或手动调用的技能）、gates（代理停止等待用户明确批准语句）。内容以 Git 版本化，可在自有边界内运行；以 Claude Code 插件形式安装，其他 IDE 另有安装步骤。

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

- route/tools/gates 三要素：工作流、技能与人工审批门
- 按任务规模选择轻路线或完整路线（1 或 3 个审批门）
- 将请求归入 15 种类型并匹配对应工作流的路由命令
- 内容在 Git 中版本化，数据不出自有边界

## 适用场景

- 团队统一各成员的 AI 编码代理指令与架构约定
- 大型功能开发中按阶段获得人工审批节点
- 让代理先读取 ARCHITECTURE.md 与约定再动手改代码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  Engineering governance and context for AI coding agents — shared instructions, architecture, standards, workflows, 
> L16: That's why we built Rosetta — open-source engineering governance and context for AI coding agents. It's not another

## 星数曲线

```mermaid
xychart-beta
    title "griddynamics/rosetta 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-17"]
    y-axis "stars" 374 --> 387
    line [375, 377, 379, 380, 381, 382, 383, 384, 385, 386, 385, 385]
```

2026-11-18 375 → 2026-12-17 385（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c03edd98e57a` · [字段定义](../../DATASET.md)*
