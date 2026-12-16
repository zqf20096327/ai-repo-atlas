# mdiri-ai/SoduWork

⭐ 10,440 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/mdiri-ai/SoduWork) · [官网](https://www.soduwork.ai) · 组织维护 · 中文 README

**团队与 agent 的自托管工作引擎：请求、执行、验收闭环**

自托管的多 harness、多 agent 协作平台：将任务以带验收标准的请求形式进入共享 issue 池，AI 补充验收标准后分配给人或 agent，由另一个 harness 的独立 AI 审查，最终由人签收；执行通过的对话可保存为插件，经审核后在团队目录共享与授权。通过统一适配器接入 7 种 harness（Pi 内置、OpenCode、DeepSeek/Qwen/Kimi/Codex 等，多数经 ACP），支持中途切换、云 runner、角色/成本/审计治理。提供源码启动、桌面安装包与 Docker 部署三种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 请求携带验收标准，独立 AI 审查加人工签收的交付闭环
- 7 种 harness 经统一适配器接入，支持中途切换并保留历史
- 对话可保存为插件，经审核、授权、版本化后在团队共享
- 自托管部署，提供角色、用量、成本与审计日志

## 适用场景

- 团队把 AI 产出纳入工单流程，由人验收后再交付
- 把个人调通的 AI 工作方法沉淀为团队可复用插件
- 在多个 agent harness 与模型间按任务分配并控制成本
- 个人用 issue 池批量处理任务，只做最终签收

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: ## The AI-native engine for teams and their agents
> L167: A harness is the agent runtime that does the work. It is not the model. SoduWork connects every harness through on
> L89: The first run installs dependencies, then starts the Hub, the admin console and the desktop client on this computer

## 星数曲线

```mermaid
xychart-beta
    title "mdiri-ai/SoduWork 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 108 --> 11493
    line [1056, 1681, 2834, 4112, 5924, 6410, 6810, 7051, 8114, 8229, 8749, 8930, 9088, 9418, 9550, 9798, 9954, 10100, 10208, 10278, 10396, 10459, 10490, 10515, 10545, 10440]
```

2026-11-17 1,056 → 2026-12-16 10,440（+9,384）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-26 · 置信度 high · 依据 README sha `5686d6d9f6d3` · [字段定义](../../DATASET.md)*
