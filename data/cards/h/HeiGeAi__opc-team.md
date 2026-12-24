# HeiGeAi/opc-team

⭐ 19 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/HeiGeAi/opc-team) · 个人维护

**给 prompt agent 加状态机/决策/风控/记忆的运维框架**

跨平台 Agent 协作框架，为基于 prompt 的 AI agent 执行过程提供工程化约束：任务状态机（task_flow）、决策履历（decision_log）、概率×影响的风险量化评分、L0/L1/L2 三级记忆，以及 SQLite/文件存储和本地看板。内置 21 角色的默认 pack 与 3/9/21 三档弹性编组、主从编排和模型路由。通过安装脚本适配 Claude Code、OpenClaw、Cursor、Windsurf、通用 CLI 和 API 工作流，Python 编写，pip 或 install.sh 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务状态机、决策履历、风险评分（概率×影响）与三级记忆四套 CLI 工具
- 3/9/21 三档弹性编组与 CEO 主 agent→sub-agent 主从编排
- 支持主/子 agent 指定不同 API provider/model 的模型路由
- 角色目录 pack 化管理，agent_convert 可导出多平台集成文件

## 适用场景

- 让 Claude Code/Cursor 里的 agent 执行过程可回放、可审计
- 团队沉淀跨任务的决策假设与方法论记忆
- 按任务强度自动决定 agent 编组规模
- 接单/报价前用 Deal Guard 做规则预检

## 场景标签

`Agent 框架` `多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: **OPC Team** 是一个跨平台的 Agent 协作框架，目标不是再造一个角色扮演 prompt，而是给 AI 执行过程加上明确的工程化约束：任务状态机、决策履历、风险量化、三级记忆，以及一组可审计的 CLI 工具。它适合跑
> L38: - **Task Flow**：任务创建、定级、状态流转、进度上报、SLA 检查。
> L50: - **Model Routing**：允许主 agent 和不同 sub-agent 指定不同 API provider / model；未配置时默认继承宿主平台模型。

## 星数曲线

```mermaid
xychart-beta
    title "HeiGeAi/opc-team 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-25 19 → 2026-12-24 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5e778c8fe0ab` · [字段定义](../../DATASET.md)*
