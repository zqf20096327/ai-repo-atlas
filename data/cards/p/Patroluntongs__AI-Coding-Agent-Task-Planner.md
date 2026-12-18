# Patroluntongs/AI-Coding-Agent-Task-Planner

⭐ 101 · 推送 2026-12-18 · [GitHub](https://github.com/Patroluntongs/AI-Coding-Agent-Task-Planner) · 个人维护

**为自主 AI 编程 agent 提供结构化任务分解的规划框架**

面向自主 AI 软件开发 agent 的结构化规划框架：将大型软件工程目标拆解为有序、可执行的子任务，维护任务间依赖关系，输出可供 LLM 解析与状态跟踪的计划格式，并支持跨开发步骤保持项目上下文。架构可扩展，可集成到现有 agent 循环、CI/CD 流水线与本地开发流程。以 Releases 页面分发二进制形式提供，README 中附有限时使用的 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构化任务分解：将功能请求与 bug 修复拆为粒度子任务
- 任务依赖关系映射，保证执行顺序
- 输出面向 LLM 消费的解析格式与状态跟踪
- 支持集成 agent 循环、CI/CD 与本地工作流

## 适用场景

- 让自主 AI agent 按顺序执行大型功能开发任务
- 为编码助手生成带依赖关系的任务计划
- 长会话开发中保持项目上下文、减少漂移

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: **AI-Coding-Agent-Task-Planner** is a structured planning framework designed specifically for autonomous AI softwar
> L17: - **Agent-Ready Format:** Outputs plans in clean, parseable formats optimized for autonomous LLM consumption and st


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `52a8cdd34cae` · [字段定义](../../DATASET.md)*
