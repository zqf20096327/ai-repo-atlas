# ParisNeo/lollms_hub

⭐ 651 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ParisNeo/lollms_hub) · 个人维护

**面向自托管用户的本地 LLM 多实例代理网关**

将多个推理后端（Ollama、vLLM、llama.cpp 及 OpenAI 兼容 API）统一为单一受管 API 的代理服务器，提供 Key 鉴权、用户管理、速率限制、负载均衡与 SSL 加密。支持 Smart Routers 按优先级/负载/语义规则路由请求、Ensembles 并行组合模型，并提供仪表盘、用量统计与模型管理界面。通过源码脚本或 Docker 部署，API 与 Ollama/OpenAI 兼容，可级联组成主从集群。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一代理多后端：Ollama 原生支持、vLLM、llama.cpp 与 OpenAI 兼容 API
- Smart Routers 路由策略：优先级、随机、最低负载及关键词/正则/语义规则
- Ensembles 组合多模型并行推理与主合成器
- 用户管理、速率限制、一键 HTTPS/SSL 与用量分析

## 适用场景

- 将多台机器上的 Ollama 实例统一纳管并做负载均衡
- 为团队 API 分发带鉴权与速率限制的访问密钥
- 组合文本模型与视觉模型实现图像理解路由

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: LoLLMs Hub is a secure, high-performance orchestration layer that unifies disparate AI backends into a single, manag
> L8: * **Ollama**: Native support for local model management and serving.
> L9: * **vLLM**: High-throughput serving for production-grade LLM clusters.

## 星数曲线

```mermaid
xychart-beta
    title "ParisNeo/lollms_hub 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-22", "2026-12-23"]
    y-axis "stars" 650 --> 656
    line [651, 652, 651, 652, 653, 654, 655, 654, 653, 651, 651]
```

2026-11-24 651 → 2026-12-23 651（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e9c40bc51f94` · [字段定义](../../DATASET.md)*
