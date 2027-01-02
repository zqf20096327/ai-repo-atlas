# radlab-dev-group/llm-router

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/radlab-dev-group/llm-router) · [官网](https://llm-router.cloud/) · 组织维护 · 中文 README

**给应用与 LLM 服务商之间加一层网关的服务**

可本地或云端部署的开源网关服务（Apache 2.0），在应用与 LLM 提供方之间加入代理层：统一 REST 接口，按 JSON 配置做多 provider 负载均衡、provider 级 failover 与模型级 fallback，支持流式转发。安全方面提供 PII 掩码插件（正则与 ML 模型两类）与 guardrail 插件；另有 FAISS 语义路由、token 用量与成本记账（Redis 计数、按 key 月度预算）。提供 Docker 镜像、Helm chart、Python SDK（同步/异步客户端）与 Flask 配置/匿名化 UI，项目拆分在多个仓库。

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

- 统一 REST 代理，支持 OpenAI 兼容、Ollama、vLLM、Anthropic、Vertex AI、Bedrock、Azure 等后端
- 负载均衡策略（least-used，Redis 共享计数）与 provider failover/模型 fallback
- 插件管线：PII 掩码、guardrail、FAISS 语义路由与 RAG
- token 用量与成本记账，含按 key 月度预算门槛

## 适用场景

- 企业内网部署统一入口，管理多个 LLM 后端的流量与负载
- 对外发请求做敏感信息掩码与内容合规检查
- 按语义自动把请求路由到不同模型
- 统计各 key/模型的 token 用量与成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **LLM Router** is a service that can be deployed on‑premises or in the cloud. It adds a
> L16: |**llm-router-api** (subdirectory)|REST proxy that routes requests to any supported LLM backend (OpenAI‑compatible,

## 星数曲线

```mermaid
xychart-beta
    title "radlab-dev-group/llm-router 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-04 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c33992cb504c` · [字段定义](../../DATASET.md)*
