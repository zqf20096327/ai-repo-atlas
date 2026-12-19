# AgileRL/AgileRL

⭐ 976 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/AgileRL/AgileRL) · [官网](https://agilerl.com) · 组织维护

**给开发者的 LLM 后训练平台 CLI/SDK：训练并部署专用 agent**

agilerl 是 AgileRL 后训练平台 Arena 的命令行工具与 Python SDK。Arena 将开源权重 LLM/VLM 训练成任务专用 agent，覆盖监督微调、偏好调优、教师模型蒸馏及单轮/多轮强化学习，并提供推理服务。用户上传自有数据集或以 Python 代码上传强化学习环境（兼容 OpenEnv reset/step API，可转换 gym 风格环境）；平台自动决定训练超参与算力配置，可用平台 GPU 或自有集群。以 agent 为工作单元，一个 URL 管理密钥、数据集、训练与评估，支持部署版本提升与回滚。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 与 Python SDK（ArenaClient）两种接入方式，训练清单每个字段均可作为命令行 flag，支持 --dry-run 预检
- 支持 supervised、preference、distillation、reinforcement 四类训练，平台自动选择超参数与训练配置
- 兼容 OpenEnv reset/step API 的任意环境，自动转换 gym 风格环境
- 同一 URL 下完成 serve、evaluate、promote/roll back，支持自有集群（arena targets）

## 适用场景

- 把开源权重 LLM 用自有对话数据做 SFT/DPO 训成领域客服 agent
- 上传 Python 强化学习环境做多轮 agentic RL 训练
- 在自有云集群上运行训练、评估与专属推理服务
- 在脚本/Notebook/CI 中通过 SDK 调用训练与部署流程

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: `agilerl` is the command-line tool and Python SDK for Arena, AgileRL's post-training platform.
> L9: Arena turns open-weight LLMs and VLMs into task-specific agents. It covers supervised fine-tuning, preference tuning
> L25: - **A Python SDK.** Use `from agilerl import ArenaClient` in scripts, notebooks and CI.

## 星数曲线

```mermaid
xychart-beta
    title "AgileRL/AgileRL 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-13", "2026-12-17", "2026-12-19"]
    y-axis "stars" 969 --> 977
    line [971, 970, 971, 973, 974, 973, 974, 975, 976, 976]
```

2026-11-20 971 → 2026-12-19 976（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c34432991432` · [字段定义](../../DATASET.md)*
