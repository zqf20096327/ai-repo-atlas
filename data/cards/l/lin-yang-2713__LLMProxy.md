# lin-yang-2713/LLMProxy

⭐ 10 · Python · 推送 2026-12-07 · [GitHub](https://github.com/lin-yang-2713/LLMProxy) · 个人维护

**LLM 安全网关与 OpenAI 兼容代理：多供应商路由、故障转移与成本控制**

以 FastAPI 实现的 LLM 网关：接收 OpenAI 兼容请求并转发至 24 个供应商（含专用适配器与通用 OpenAI 兼容适配器），处理格式翻译、流式传输、错误映射与故障转移链。内置字节级 ASGI 防火墙、注入评分、PII 掩码、审计账本与 HMAC 响应签名，按日预算自动降级路由。默认单实例运行：多实例/多 worker 会各自持有预算计数器导致预算失效，通过镜像 Docker 运行或源码 install.sh 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个端点接入 24 个供应商，OpenAI 兼容的 drop-in 替换
- 6 层安全管线：ASGI 防火墙、威胁评分、PII 检测、响应净化、审计账本、HMAC 签名
- EMA 加权智能路由与每日预算耗尽时的自动降级（HTTP 402）
- 18 个 Redis 支持的市场插件，可用 Python 或 WASM 编写

## 适用场景

- 为多个 LLM 供应商提供统一 OpenAI 兼容接入点与自动故障转移
- 在网关层拦截提示注入并掩码 PII 数据
- 按日预算控制模型调用成本并自动切换到降级链路
- 通过 .env 声明接入 LM Studio/vLLM/Ollama 等本地端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Security gateway for Large Language Models. Routes requests across 24 providers with automatic fallback, cost-aware 
> L14: - **One endpoint, 24 providers** -- Send OpenAI-compatible requests and let the proxy handle translation, failover,

## 星数曲线

```mermaid
xychart-beta
    title "lin-yang-2713/LLMProxy 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-13", "2026-12-17"]
    y-axis "stars" 8 --> 11
    line [9, 10, 10]
```

2026-10-18 9 → 2026-12-17 10（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `64f51fbad6cf` · [字段定义](../../DATASET.md)*
