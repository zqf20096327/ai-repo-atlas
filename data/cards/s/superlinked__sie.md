# superlinked/sie

⭐ 3,608 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/superlinked/sie) · [官网](https://superlinked.com) · 组织维护

**给 agent 用的自托管推理服务器：一个集群跑全所需模型**

SIE（Superlinked Inference Engine）是开源推理引擎，通过统一 API 服务 agent 所需的各任务模型：检索嵌入与重排、文档转 markdown、结构化输出、内容安全、agent 循环、翻译、转录与视觉。内置预配置模型目录，按需加载与 LRU 逐出，单集群可服务 100+ 模型。提供 OpenAI/Anthropic 兼容 API、Python/TypeScript SDK，附 Kubernetes/Helm 部署配置、KEDA 自动缩放与 Grafana 面板。各模型有各自许可证，部分不允许商用。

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

- OpenAI 兼容 API（/v1/embeddings、/v1/chat/completions 等）与 Anthropic Messages 兼容端点
- 多模型同时服务，按需加载与 LRU 逐出，预配置模型目录覆盖 10 类任务
- 提供 Kubernetes/Helm 部署、KEDA 自动缩放、Grafana 面板与负载均衡网关
- 集成 LangChain、LlamaIndex、Haystack、DSPy、CrewAI 等框架

## 适用场景

- 为 agent 应用自托管全部模型推理，替代按任务分别部署的模型服务器
- 统一暴露嵌入、重排、OCR、结构化抽取、内容安全等推理能力
- 在 Kubernetes 上部署可自动缩放的多模型推理集群

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L34: SIE is an open-source inference engine that runs the models behind every agent task through one API: search and ret
> L36: - OpenAI-compatible API for drop-in migration: `/v1/embeddings`, `/v1/chat/completions`, `/v1/completions`, `/v1/re

## 星数曲线

```mermaid
xychart-beta
    title "superlinked/sie 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 3559 --> 3612
    line [3563, 3567, 3568, 3571, 3576, 3579, 3582, 3583, 3582, 3584, 3586, 3591, 3593, 3594, 3596, 3599, 3600, 3603, 3605, 3604, 3605, 3606, 3608]
```

2026-11-27 3,563 → 2026-12-26 3,608（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3d3447201bdc` · [字段定义](../../DATASET.md)*
