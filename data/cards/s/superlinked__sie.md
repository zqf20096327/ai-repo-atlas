# superlinked/sie

⭐ 3,616 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/superlinked/sie) · [官网](https://superlinked.com) · 组织维护

**自托管推理服务器：一个集群跑 agent 所需的开放模型**

SIE（Superlinked Inference Engine）是开源推理引擎，把 agent 任务背后的模型通过统一 API 运行：检索、文档转 markdown、结构化输出、内容安全、agent 循环、翻译/转录/视觉/语音等任务，每类任务下提供可替换的模型目录（100+ 模型，按需加载与 LRU 驱逐）。兼容 OpenAI 与 Anthropic Messages API 以便直接迁移，附带 Python/TypeScript SDK、Kubernetes/Helm 部署配置、KEDA 自动扩缩容与 Grafana 面板。各模型许可独立，部分不允许商用。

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

- 兼容 OpenAI API（embeddings/chat/completions/responses/moderations 等）与 Anthropic Messages API
- 按任务组织的预配置模型目录：检索、OCR、结构化输出、分类、护栏、翻译、语音等
- 多模型同集群运行，按需加载与 LRU 驱逐，含队列容错机制
- 提供 Kubernetes/Helm、KEDA 扩缩容与 Grafana 仪表盘部署配置

## 适用场景

- 为多 agent 应用集中托管检索、OCR、生成等模型推理
- 用兼容 OpenAI 的单一代替每任务独立部署的模型服务器
- 在自有云/Kubernetes 集群上运行可扩缩的生产推理栈

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L34: SIE is an open-source inference engine that runs the models behind every agent task through one API: search and ret
> L36: - OpenAI-compatible API for drop-in migration: `/v1/embeddings`, `/v1/chat/completions`, `/v1/completions`, `/v1/re
> L40: - Ships Kubernetes and Helm deployment configs for the load-balancing gateway, KEDA autoscaling, and Grafana dashbo

## 星数曲线

```mermaid
xychart-beta
    title "superlinked/sie 星数(近 22 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 3567 --> 3620
    line [3571, 3576, 3579, 3582, 3583, 3582, 3584, 3586, 3591, 3593, 3594, 3596, 3599, 3600, 3603, 3605, 3604, 3605, 3606, 3608, 3607, 3616]
```

2026-12-01 3,571 → 2026-12-30 3,616（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `94c3134503af` · [字段定义](../../DATASET.md)*
