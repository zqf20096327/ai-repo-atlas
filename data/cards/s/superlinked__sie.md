# superlinked/sie

⭐ 3,605 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/superlinked/sie) · [官网](https://superlinked.com) · 组织维护

**自托管推理服务器：一个集群为 agent 提供所需全部模型**

SIE 是开源推理引擎，通过统一 API 服务搜索检索、文档转 markdown、结构化输出、内容安全、agent 循环、翻译、转录、视觉等任务，支持 100+ 模型按需加载与 LRU 驱逐。提供 OpenAI 兼容端点、预配置模型目录、Python/TypeScript SDK，附带 Kubernetes/Helm 部署配置、KEDA 自动扩缩与 Grafana 仪表盘。限制：原生安装需 Python 3.12/3.13，生成任务需 NVIDIA GPU 或 Apple Silicon MLX。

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

- 一个集群统一服务 100+ 模型，按需加载与 LRU 驱逐
- OpenAI 兼容 API（/v1/embeddings、/v1/chat/completions 等）可直接迁移
- 覆盖检索、OCR、结构化输出、分类、内容安全、agent 循环、翻译、语音等任务
- Kubernetes/Helm 部署、KEDA 自动扩缩、Grafana 仪表盘

## 适用场景

- 为 agent 应用自托管统一推理后端
- 单 GPU 上同时运行多个模型
- 生产集群部署推理网关与自动扩缩

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9:  Self-hosted inference for agents. Every open model your agents call, served from one cluster in your cloud.
> L34: SIE is an open-source inference engine that runs the models behind every agent task through one API: search and ret
> L36: - OpenAI-compatible API for drop-in migration: `/v1/embeddings`, `/v1/chat/completions`, `/v1/completions`, `/v1/re

## 星数曲线

```mermaid
xychart-beta
    title "superlinked/sie 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3527 --> 3612
    line [3534, 3538, 3545, 3563, 3567, 3568, 3571, 3576, 3579, 3582, 3583, 3582, 3584, 3586, 3591, 3593, 3594, 3596, 3599, 3600, 3603, 3605, 3604, 3605]
```

2026-11-24 3,534 → 2026-12-23 3,605（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a1abd4499380` · [字段定义](../../DATASET.md)*
