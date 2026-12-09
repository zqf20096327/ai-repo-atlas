# corticalstack/awesome-foundry-nextgen

⭐ 32 · Jupyter Notebook · MIT · 推送 2026-12-02 · [GitHub](https://github.com/corticalstack/awesome-foundry-nextgen) · 组织维护

**面向企业 AI 开发者的 Azure Foundry 实操实验手册（16 个 Notebook 实验）**

围绕 Microsoft Foundry（Azure 企业 AI 统一 PaaS）的动手实验系列，以 Notebook + Bicep 形式覆盖 16 个主题：平台配置、Hub/spoke 架构、治理策略、APIM 网关推理路径、17 个子实验的 Agent 开发（含托管 Copilot SDK 与 Claude Agent SDK agent、MCP 工具、人机协同、REST 调用）、Foundry IQ 知识库、三层 guardrails、PyRIT 红队扫描与知识蒸馏微调。全程使用 DefaultAzureCredential 认证，实验按依赖顺序编号，面向平台运营者、模型构建者与应用开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个实验按依赖顺序编排，含 Notebook 与 Bicep 基础设施代码
- Agent 实验拆分为 17 个子实验，覆盖 MCP、托管 agent、记忆、评估与可观测性
- 全程 DefaultAzureCredential 认证，Notebook 不使用管理员密钥
- 包含 PyRIT 红队扫描与 gpt-5.4-mini 到 Phi-4-mini 的 LoRA 知识蒸馏实验

## 适用场景

- 学习 Azure Foundry 的配置、治理与多项目架构部署
- 练习构建、评估与托管 AI agent（含 MCP 工具接入）
- 为 Foundry 项目配置 guardrails 并执行红队测试
- 上手 Foundry IQ 知识库与多 agent 路由模式

## 场景标签

`教程课程` `微调` · 领域:学习与行业

## 证据(README 行号)

> L11: A hands-on lab series for **Microsoft Foundry NextGen** - Azure's unified PaaS for enterprise AI
> L44: Labs are numbered roughly in dependency order - start with the conceptual overviews

## 星数曲线

```mermaid
xychart-beta
    title "corticalstack/awesome-foundry-nextgen 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-13", "2026-11-27", "2026-12-07", "2026-12-09"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 32, 32]
```

2026-11-10 29 → 2026-12-09 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b17fa42d79a7` · [字段定义](../../DATASET.md)*
