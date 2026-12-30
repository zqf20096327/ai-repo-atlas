# mirkolenz/llmhop

⭐ 17 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/mirkolenz/llmhop) · [官网](https://mirkolenz.github.io/llmhop/) · 个人维护

**面向自托管推理的无状态 Go HTTP 路由，按模型分发请求**

以单端口多模型为目标的反向代理：读取请求中的 model 字段，按配置将其转发到匹配的 OpenAI 兼容后端，支持别名与通配符路由、从配置生成的 models API、健康/就绪探测、JSON 指标、SIGHUP 热重载与优雅排水。提供基于 rendezvous 哈希与有界负载的无状态前缀缓存亲和、故障转移、重试、客户端密钥认证与按客户端的并发/速率/模型策略。纯 Go、无 CGO、无状态，可置于任意负载均衡之后；以静态二进制、Docker 镜像与 NixOS 模块形式发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 model 字段路由到 vLLM/SGLang/llama.cpp 等 OpenAI 兼容后端
- 无状态前缀缓存亲和与 data-parallel rank 支持
- 客户端密钥认证与按客户端的策略（模型、并发、速率）
- 提供健康检查、就绪探测、JSON 指标与配置热重载

## 适用场景

- 在单一端口后托管多个本地推理服务并按模型分发
- 多副本推理服务间做会话亲和与故障转移
- 为不同客户端分配模型与请求配额

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: One port, many models: A tiny, stateless HTTP router for OpenAI-compatible LLM inference backends.
> L5: LLMhop reads the `model` field of an incoming request and reverse-proxies it to the matching backend.
> L12: - Ships as a static binary, a Docker image and a hardened NixOS module running llama.cpp, SGLang or vLLM behind llm

## 星数曲线

```mermaid
xychart-beta
    title "mirkolenz/llmhop 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-21", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 13 --> 18
    line [14, 15, 16, 17, 17]
```

2026-12-01 14 → 2026-12-30 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d8daab925d5a` · [字段定义](../../DATASET.md)*
