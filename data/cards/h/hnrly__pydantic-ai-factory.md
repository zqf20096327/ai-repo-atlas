# hnrly/pydantic-ai-factory

⭐ 3 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/hnrly/pydantic-ai-factory) · [官网](https://hnrly.github.io/pydantic-ai-factory/) · 个人维护

**基于 Pydantic AI 的 AI 工厂流程编排库**

一个 Python 库（v0.1，alpha），把 agent 工作组织为 Mission→Station→Gate→Approval 四段流程：agent 在站点执行工作，纯代码 gate 依据记录的证据判定（模型不决定 gate），未通过则返工，最终由人审批。产物为内容寻址的不可变记录。核心包与软件领域包分离，提供 CLI 命令，离线路径无需模型 key。Python 3.11–3.14，MIT 许可，API 可能在 1.0 前变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Mission→Station→Gate→Approval 四段流程与有界返工机制
- 纯代码 gate 判定记录证据，模型不决定 gate
- 不可变、内容寻址的 artifact 记录
- 通用核心与软件领域双包分发，CLI 离线运行无需模型 key

## 适用场景

- 给 Pydantic AI agent 工作流加入代码化质检门
- 需要保留可追溯执行记录并人工审批的场景
- 为软件设计类任务搭建流水线（首个 Design 站点）

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: An agent saying it finished is not the same as the work being right. Pydantic AI Factory is a Python library that s
> L41: Did the station run? Did its output pass a gate that reads real evidence? A factory keeps those two questions apart

## 星数曲线

```mermaid
xychart-beta
    title "hnrly/pydantic-ai-factory 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b377c6b97610` · [字段定义](../../DATASET.md)*
