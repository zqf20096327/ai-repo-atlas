# superlinked/sie

⭐ 3,606 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/superlinked/sie) · [官网](https://superlinked.com) · 组织维护

**自托管推理服务器：一个集群为 agent 提供多类模型调用**

SIE 是开源推理引擎，通过统一 API 为 agent 任务提供模型服务，覆盖检索、文档转 markdown、结构化输出、内容安全、agent 循环及翻译、转录、视觉调用，支持按需加载与 LRU 淘汰同时服务多个模型。提供 OpenAI 与 Anthropic 兼容 API、预配置模型目录，附带 Kubernetes/Helm 部署配置与 KEDA 自动伸缩。模型各有独立许可，部分不允许商用；原生安装需 Python 3.12/3.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容端点与 Anthropic Messages 兼容 API
- 按需加载与 LRU 淘汰机制下多模型并行服务
- 预配置 100+ 模型目录，含 MTEB 基准数据
- 提供 Kubernetes/Helm 部署配置与 KEDA 缩容到零

## 适用场景

- 为 agent 应用统一托管检索、生成、转录等多类模型
- 替代按任务分散部署的多个模型服务器
- 在自有云环境搭建带自动伸缩的生产推理集群
- 在单张 GPU 上调度多个模型共享显存

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9:  Self-hosted inference for agents. Every open model your agents call, served from one cluster in your cloud.
> L34: SIE is an open-source inference engine that runs the models behind every agent task through one API: search and ret

## 星数曲线

```mermaid
xychart-beta
    title "superlinked/sie 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3532 --> 3612
    line [3538, 3545, 3563, 3567, 3568, 3571, 3576, 3579, 3582, 3583, 3582, 3584, 3586, 3591, 3593, 3594, 3596, 3599, 3600, 3603, 3605, 3604, 3605, 3606]
```

2026-11-25 3,538 → 2026-12-24 3,606（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `93f7e31ef418` · [字段定义](../../DATASET.md)*
