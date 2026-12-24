# AgileRL/AgileRL

⭐ 976 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/AgileRL/AgileRL) · [官网](https://agilerl.com) · 组织维护

**在 Arena 平台上训练与部署 LLM agent 的 CLI 与 SDK**

agilerl 是 AgileRL 后训练平台 Arena 的命令行工具与 Python SDK。Arena 将开源权重 LLM 与 VLM 转为任务专用 agent，覆盖监督微调、偏好调优、从教师模型蒸馏、单轮与多轮强化学习，并部署训练后的 agent 提供推理。平台自动按算力配置训练作业，可用平台 GPU 或自有集群；RL 环境支持 OpenEnv reset/step API 并转换 gym 风格环境。安装后需登录 Arena 平台账号使用；3.0 起不再包含经典 RL 框架与进化 HPO 模块。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- CLI 以 agent 为工作单元：URL、密钥、数据集、训练与评估统一管理
- 短 manifest 即可发起训练，超参数由平台决定，--quote 可预检
- 支持自有集群运行训练、评估与专用推理（arena compute list）
- Python SDK（from agilerl import ArenaClient）可用于脚本、notebook 与 CI

## 适用场景

- 用自己的数据集微调出支持客服的专用 agent 并部署
- 上传 Python 环境做强化学习训练并管理评估与回滚
- 在自有云集群上运行训练与专用推理

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: `agilerl` is the command-line tool and Python SDK for Arena, AgileRL's post-training platform.
> L9: Arena turns open-weight LLMs and VLMs into task-specific agents. It covers supervised fine-tuning, preference tuning

## 星数曲线

```mermaid
xychart-beta
    title "AgileRL/AgileRL 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-13", "2026-12-17", "2026-12-24"]
    y-axis "stars" 972 --> 977
    line [973, 974, 973, 974, 975, 976, 976]
```

2026-11-25 973 → 2026-12-24 976（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `266095cec132` · [字段定义](../../DATASET.md)*
