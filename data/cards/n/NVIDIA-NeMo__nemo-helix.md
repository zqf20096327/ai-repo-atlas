# NVIDIA-NeMo/nemo-helix

⭐ 176 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/NVIDIA-NeMo/nemo-helix) · [官网](https://docs.nvidia.com/nemo-helix) · 组织维护

**给生产 agent 团队的评估与加固控制平面**

面向在生产环境运行 agent 的团队：在其自有基础设施上部署的控制平面，用于评估 agent 行为、测试变更并度量结果。能力按模块插件组织，覆盖连接与可观测性、数据合成、提示与超参优化、微调（LoRA/SFT/DPO/GRPO）、评估（LLM-as-judge、RAG 指标）与安全（guardrails、红队、沙箱）。通过 REST API、CLI、Python SDK 与 NeMo Studio web UI 访问；本地运行或部署到 Kubernetes，默认本地模式依赖 Docker。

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

- 模块化插件：执行、沙箱、存储、密钥、认证、推理中间件均可替换为自有实现
- 能力覆盖评估、优化、微调与安全（garak 红队、jailbreak 检测、PII 脱敏）
- CLI、REST API、Python SDK、Studio web UI 与编码 agent skills 多入口
- 内置 Compass（生产 trace 失败定位）与 Eval Author（生成评估任务）两个 agent

## 适用场景

- 上线前对 agent 候选版本跑基准与评估打分
- 分析生产 trace 定位 agent 失败原因并沉淀评估任务
- 给 agent 加内容安全 guardrails 与越狱检测
- 用自有数据对开源模型做 LoRA/DPO 微调并部署

## 场景标签

`LLM 可观测性` `模型评测` `微调` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L12: NeMo Helix is an open source control plane for improving and hardening production agents. It runs on your infrastru
> L113: |**Connectivity & Observability**|Connect agents to Helix and see what they actually do in production|NeMo Fabric 
> L117: |**Evaluation**|Score candidates against your benchmarks before you ship them|NeMo Gym environments, Harbor eval s

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-NeMo/nemo-helix 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 149 --> 178
    line [151, 153, 154, 156, 157, 158, 159, 160, 159, 160, 161, 163, 165, 167, 168, 170, 171, 173, 174, 175, 176]
```

2026-11-24 151 → 2026-12-23 176（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cbd457afdca4` · [字段定义](../../DATASET.md)*
