# superlinked/sie

⭐ 3,582 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/superlinked/sie) · [官网](https://superlinked.com) · 组织维护

**为 agent 自托管 100+ 开放模型的统一推理服务器与集群**

SIE（Superlinked Inference Engine）是一个自托管推理引擎，把 agent 所需的各类模型——检索嵌入与重排、文档转 Markdown、结构化输出、分类与决策、内容安全、agent 循环、翻译、语音转写与图像理解——收敛到单一 API 与一个集群中，按需加载模型并以 LRU 淘汰。提供 OpenAI 兼容端点（/v1/embeddings、/v1/chat/completions 等）便于迁移，内置预配置模型目录，附 Kubernetes/Helm 部署配置、KEDA 自动伸缩与 Grafana 看板。提供 Python 与 TypeScript SDK，及 LangChain、LlamaIndex、Qdrant 等九项集成。遥测自 0.13.0 起默认关闭。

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

- OpenAI 兼容 API（/v1/embeddings、/v1/chat/completions、/v1/completions、/v1/responses）
- 100+ 模型按需加载与 LRU 淘汰，覆盖检索、OCR、分类、生成、语音等任务
- Kubernetes/Helm 部署配置，含 KEDA 自动伸缩（缩至零）与 Grafana 看板
- Python 与 TypeScript SDK，及 LangChain/LlamaIndex/Qdrant 等九项集成

## 适用场景

- 为 agent 应用在自有云中自托管搜索、OCR、安全审核等模型推理
- 用 OpenAI 兼容端点把现有调用迁移到自托管开放模型
- 以 Helm/KEDA 在生产集群部署可伸缩的多模型推理服务
- 通过 MCP 从 Claude 等 MCP 客户端卸载文档与结构化输出任务以节省 token

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9:  Self-hosted inference for agents. Every open model your agents call, served from one cluster in your cloud.
> L26: SIE is an open-source inference engine that runs the models behind every agent task through one API: search and ret
> L152: The same code works against a production cluster. SIE ships a load-balancing gateway and Kubernetes deployment sur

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `5857473317e9` · [字段定义](../../DATASET.md)*
