# superlinked/sie

⭐ 3,605 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/superlinked/sie) · [官网](https://superlinked.com) · 组织维护

**为 agent 提供自托管统一推理服务的开源推理引擎**

SIE 是一个自托管的开源推理服务器/集群，通过单一 OpenAI 兼容 API（/v1/embeddings、/v1/chat/completions 等）为 agent 所需的多类任务提供推理：检索嵌入与重排、文档转 Markdown、结构化输出、分类、内容安全判定、agent 循环、翻译、语音转写与图像理解，预置 100+ 模型目录并按需加载、LRU 驱逐。支持 Python/TypeScript SDK；生产部署提供 Kubernetes/Helm 配置、KEDA 自动伸缩与 Grafana 仪表盘。0.13.0 前默认开启匿名遥测，之后需显式开启。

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

- OpenAI 兼容 API 覆盖 embeddings/chat/completions/responses 四端点
- 多模型并存：按需加载与 LRU 驱逐，单 GPU 可共享多模型
- 预置 100+ 模型目录：bge-m3、SPLADE、Qwen3、GLiNER、SigLIP 等
- 提供 Kubernetes/Helm 部署、KEDA 缩容到零与 Grafana 仪表盘

## 适用场景

- 为 agent 应用统一托管检索、OCR、生成等多类模型
- 将 OpenAI 格式的调用迁移到自有云的自托管推理
- 多模型共享 GPU 并自动加载/卸载以节省显存
- 用 Helm/KEDA 在云上部署可伸缩的推理集群

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9:  Self-hosted inference for agents. Every open model your agents call, served from one cluster in your cloud.
> L34: SIE is an open-source inference engine that runs the models behind every agent task through one API: search and ret
> L173: The same code works against a production cluster. SIE ships a load-balancing gateway and Kubernetes deployment sur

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `38a9884ae7ce` · [字段定义](../../DATASET.md)*
