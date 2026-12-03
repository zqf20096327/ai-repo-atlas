# vectora-os/kit

⭐ 5 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/vectora-os/kit) · 组织维护

**为代码仓库安装一套 AI 工程组织的框架**

安装进新或现有仓库后提供一套 AI 工程组织：37 个分属 12 个部门的 agent、133 个技能、18 个工作流与 16 个 playbook、4 个决策 council、持久化 Project Brain 记忆、任务路由运行时和合并前质量门。支持 solo-dev、enterprise、startup 等 11 个激活配置，兼容 Claude Code、Codex、OpenCode、Cursor、Windsurf、GitHub Copilot 等运行时。工具链无依赖，通过 npx 从仓库直接运行安装器，不全局安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 37 个 agent 与 133 个技能按部门/分区组织，11 种激活配置
- Project Brain 持久记忆：ADR、RFC、模式、事故与发布历史，一条命令检索
- 运行时链路：任务→路由→规划→记忆加载→agent 会话→评审，支持并行阶段与人工门
- 锁式更新机制，升级框架版本时不覆盖用户修改

## 适用场景

- 在空目录初始化新项目，从第一天起配好 agent、方法与质量门
- 为现有仓库检测技术栈并叠加 AI 工程流程
- 个人开发者用 solo-dev 配置组建 AI 团队规划、构建、评审与发布
- 企业按部门组织架构、审批矩阵与 git 审计追踪管理 AI 工程

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Vectora Kit: an AI engineering organization for any repository.** Install it into a new or existing project and ge
> L44: |Runtime|Task → router → planner → memory loader and skill selection → agent session → evaluator → reviewer, with r


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `2874a19abff8` · [字段定义](../../DATASET.md)*
