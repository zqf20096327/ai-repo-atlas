# ai-process/ktms

⭐ 33 · Go · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/ai-process/ktms) · [官网](https://ai-process.dev) · 组织维护

**自托管 LLM 网关：统一端点、密钥托管与规则路由**

以 Go 单二进制运行的自托管 LLM 网关与模型调度服务：服务只访问一个端点，网关持有并加密存储各厂商 API 密钥（AES-256-GCM，存于 Postgres），按规则将请求映射到模型链并在故障时回退，执行限速与 USD 消费上限，并逐调用记录用量。提供 gRPC 双服务（9090 端口）与 OpenAI 兼容 HTTP API（8080 端口），配置以单个 YAML 声明式管理。快速启动依赖 Docker Compose 及 Postgres、Redis。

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

- 厂商密钥集中加密存储，客户端不可见
- 基于 needs/attributes 与规则的模型路由，运行时可改，含回退与熔断
- 兼容 OpenAI /v1、OpenAI Responses 与 Anthropic Messages API
- 支持自有硬件节点（Ollama/vLLM/llama.cpp/FreeToken）与受限数据本地路由

## 适用场景

- 为多个内部服务统一管理 LLM 密钥与配额
- 按成本与能力规则在多家厂商间路由请求
- 将受限数据请求限制在自有推理节点上运行
- 为已有 OpenAI SDK 或 CLI 改指向网关而不改代码

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: A self-hosted LLM gateway and model switchboard. Your services talk to one endpoint; Keystone holds
> L36: - **Drop-in APIs.** OpenAI-compatible `/v1`, the OpenAI Responses API and the Anthropic Messages
> L62: |`ktms.v1.GatewayService`|`GenerateText`, `GenerateTextStream`, `SubmitBatch`, `GetBatch`, `ListBatchResults`, `Can

## 星数曲线

```mermaid
xychart-beta
    title "ai-process/ktms 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-21", "2026-11-27", "2026-12-06", "2026-12-08"]
    y-axis "stars" 21 --> 34
    line [22, 23, 25, 33, 33]
```

2026-11-08 22 → 2026-12-08 33（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ddd651e78e83` · [字段定义](../../DATASET.md)*
