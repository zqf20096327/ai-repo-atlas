# AgileRL/AgileRL

⭐ 974 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/AgileRL/AgileRL) · [官网](https://agilerl.com) · 组织维护

**终端里训练并部署专用 LLM agent 的 CLI 与 SDK**

agilerl 是 Arena 后训练平台的命令行工具与 Python SDK：通过 YAML manifest 提交监督微调、偏好调优、蒸馏与单/多轮强化学习任务，平台自动配置训练规模，训练后的 agent 可部署为推理服务。支持上传自有数据集与环境（遵循 OpenEnv reset/step API），提供显存预估、环境校验、实验追踪等 CLI 命令，并可注册自有集群或通过 Snowflake 原生应用训练。支持 Python 3.10–3.14，Apache 2.0 许可。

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

- arena experiments submit 以 YAML manifest 提交实验，实验即代码
- arena memory estimate 在启动前预估显存占用与最长可训练上下文
- 支持 OpenEnv reset/step API 环境，并可转换 gym 风格环境
- 提供 Python SDK（ArenaClient）用于脚本、notebook 与 CI

## 适用场景

- 把开源权重 LLM 微调成特定任务的 agent 并部署推理
- 训练前预估显存，判断任务能否在自己的 GPU 上运行
- 用自有对话数据（含工具调用）做监督微调或强化学习

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: `agilerl` is the command-line tool and Python SDK for Arena, AgileRL's post-training platform.
> L9: Arena turns open-weight LLMs and VLMs into task-specific agents. It covers supervised fine-tuning, preference tuning

## 星数曲线

```mermaid
xychart-beta
    title "AgileRL/AgileRL 星数(近 15 点)"
    x-axis ["2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-12-02"]
    y-axis "stars" 958 --> 975
    line [961, 962, 959, 966, 967, 968, 967, 969, 970, 971, 970, 971, 973, 974, 974]
```

2026-10-30 961 → 2026-12-02 974（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `6739b010a247` · [字段定义](../../DATASET.md)*
