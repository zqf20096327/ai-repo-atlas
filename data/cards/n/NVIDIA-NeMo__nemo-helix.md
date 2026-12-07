# NVIDIA-NeMo/nemo-helix

⭐ 161 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/NVIDIA-NeMo/nemo-helix) · [官网](https://docs.nvidia.com/nemo-helix) · 组织维护

**生产 Agent 的评估加固控制平面：评估、优化与安全护栏**

面向已在生产环境部署 Agent 的团队：NeMo Helix 是运行在自有基础设施（本地或 Kubernetes）的开源控制平面，用于评估 Agent 行为、测试变更并通过可重复工作流度量结果。机制上采用模块化插件提供 Agent 执行、沙箱、文件存储、密钥、认证、模型管理与推理中间件，各能力均有默认实现且可替换为自有设施。通过 REST API、CLI、Python SDK 与 NeMo Studio Web UI 访问；内置 Compass（分析生产 trace 定位失败）与 Eval Author（将失败转为评估任务）两个 Agent。限制：默认本地模式依赖 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 评估能力：NeMo Gym 环境、Harbor 评估套件、LLM-as-judge 与 RAG 指标
- 安全能力：内容安全/越狱检测/PII 脱敏护栏与 garak 红队测试
- 优化与微调：Prompt 优化、超参搜索、LoRA/SFT/DPO/GRPO
- 技能可安装进 Claude Code/Cursor 等编码 Agent，用自然语言驱动平台

## 适用场景

- 上线前对候选 Agent 按基准打分评估
- 为生产 Agent 添加内容安全护栏与红队测试
- 微调开源模型并评估后部署
- 从生产 trace 中定位 Agent 失败原因

## 场景标签

`模型评测` `微调` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L12: NeMo Helix is an open source control plane for improving and hardening production agents. It runs on your infrastru
> L18: **Prerequisites:** Python 3.12-3.14, uv, and an API key for an inference provider (OpenRouter, OpenAI, Anthropic, G

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-NeMo/nemo-helix 星数(近 20 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 123 --> 164
    line [126, 138, 143, 144, 145, 146, 148, 149, 150, 151, 153, 154, 156, 157, 158, 159, 160, 159, 160, 161]
```

2026-11-07 126 → 2026-12-07 161（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9e7ff40d26da` · [字段定义](../../DATASET.md)*
