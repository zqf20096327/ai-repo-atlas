# superlinked/sie

⭐ 3,582 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/superlinked/sie) · [官网](https://superlinked.com) · 组织维护

**给 agent 开发者的自托管推理服务器：一个集群跑全部所需模型**

SIE 是开源推理引擎，通过一个 API 服务 agent 任务背后的全部模型：检索与重排、文档转 markdown、结构化输出、内容安全、agent 循环及翻译、转录、视觉调用，预置 100+ 模型按需加载并提供 LRU 淘汰。提供 OpenAI 兼容 API（/v1/embeddings、/v1/chat/completions 等）便于迁移，随附 Kubernetes/Helm 部署配置、KEDA 自动伸缩与 Grafana 面板，并集成 LangChain、LlamaIndex 等 9 个框架与向量库。面向需要在自有云中自托管推理的开发者与团队。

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

- OpenAI 兼容 API：/v1/embeddings、/v1/chat/completions、/v1/completions、/v1/responses
- 一个集群同时服务多个模型，按需加载与 LRU 淘汰
- 预置模型目录覆盖检索、OCR、分类、守卫、翻译、转录、TTS 等任务
- 随附 Kubernetes/Helm 部署、KEDA 缩容到零与 Grafana 面板

## 适用场景

- 在自有云中为 agent 搭建统一的模型推理后端
- 为 RAG 流水线提供嵌入、重排与文档解析服务
- 用 Kubernetes 生产集群托管并自动伸缩推理负载
- 通过 MCP 把文档与结构化输出任务从客户端卸载到集群

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9:  Self-hosted inference for agents. Every open model your agents call, served from one cluster in your cloud.
> L26: SIE is an open-source inference engine that runs the models behind every agent task through one API: search and ret
> L31: - Ships Kubernetes and Helm deployment configs for the load-balancing gateway, KEDA autoscaling, and Grafana dashbo

## 星数曲线

```mermaid
xychart-beta
    title "superlinked/sie 星数(近 24 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 3427 --> 3596
    line [3457, 3459, 3441, 3478, 3482, 3506, 3511, 3514, 3517, 3519, 3522, 3528, 3529, 3533, 3534, 3538, 3545, 3563, 3567, 3568, 3571, 3576, 3579, 3582]
```

2026-11-01 3,457 → 2026-12-04 3,582（+125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `22b4afeeb5ea` · [字段定义](../../DATASET.md)*
