# superlinked/sie

⭐ 3,586 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/superlinked/sie) · [官网](https://superlinked.com) · 组织维护

**为 agent 自托管统一推理集群：一个 API 服务其所需全部开源模型**

SIE 是一个自托管开源推理引擎，将 agent 任务背后的模型通过一个 API 运行：检索重排、文档转 markdown、结构化输出、分类、内容安全判定、agent 循环及翻译、转录、视觉等。提供 OpenAI 兼容端点（/v1/embeddings 等），预置 100+ 模型目录并按需加载、LRU 驱逐；附带 Kubernetes/Helm 部署配置、KEDA 自动伸缩与 Grafana 面板，集成 LangChain、LlamaIndex 等框架与向量库。文本生成需 GPU 或 Apple Silicon MLX；0.13.0 起遥测默认关闭。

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
- 多模型同时服务，按需加载与 LRU 驱逐
- 覆盖 10 类任务：检索、OCR、结构化输出、分类、内容安全、agent 循环、翻译、视觉、转录、TTS
- Kubernetes/Helm/KEDA/Grafana 部署面与 Terraform 模块（ACK/EKS/AKS/GKE）

## 适用场景

- 为 agent 系统自托管全部开源模型推理，统一到一个 API
- 为 RAG 流水线提供嵌入、重排与文档转 markdown
- 在自有云上搭建负载均衡的多模型推理集群并自动伸缩

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9:  Self-hosted inference for agents. Every open model your agents call, served from one cluster in your cloud.
> L26: SIE is an open-source inference engine that runs the models behind every agent task through one API: search and ret
> L31: - Ships Kubernetes and Helm deployment configs for the load-balancing gateway, KEDA autoscaling, and Grafana dashbo

## 星数曲线

```mermaid
xychart-beta
    title "superlinked/sie 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3468 --> 3594
    line [3478, 3482, 3506, 3511, 3514, 3517, 3519, 3522, 3528, 3529, 3533, 3534, 3538, 3545, 3563, 3567, 3568, 3571, 3576, 3579, 3582, 3583, 3582, 3584, 3584]
```

2026-11-08 3,478 → 2026-12-08 3,584（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `253a3bda2614` · [字段定义](../../DATASET.md)*
