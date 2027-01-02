# azrtydxb/Fastllm-proxy

⭐ 110 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/azrtydxb/Fastllm-proxy) · [官网](https://fastllm.azrty.com/) · 个人维护

**面向自托管推理的低开销 LLM 网关/路由器**

用 Rust 编写的 LLM 路由网关，将 vLLM、SGLang、llama.cpp 等自托管推理后端与 81 个服务商置于单一 OpenAI 兼容端点之后。请求路径无 I/O、响应体不做解析重编码，提供缓存亲和路由（共享前缀请求回送到已持有 KV 缓存的节点）、RBAC、速率限制、token 预算、前端模型与规则/语义路由、故障转移，以及内置于二进制的 13 屏管理 UI。读取 LiteLLM 格式配置文件，可无缝替换现有部署。README 含与 LiteLLM 的自测基准数据。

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

- 单一 OpenAI 兼容端点前置 81 个服务商与自托管 vLLM/SGLang/llama.cpp/Ollama
- 请求路径无 I/O、响应体原样透传，不解析 SSE 分块
- 缓存亲和路由：共享前缀请求回送到已持有 KV 缓存的节点
- RBAC、速率限制、token 预算、前端模型规则与语义路由

## 适用场景

- 为多个自托管 vLLM/SGLang 节点做统一入口与负载路由
- 按角色和模型给团队分发真实 API key 并做用量核算
- GPU 有空闲时走本地模型、高峰时回落到云服务商的路由配置
- 替换 LiteLLM 格式的现有网关配置而无需重写

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: **The lowest-overhead LLM router.** Production-ready, highly available, and one OpenAI-compatible endpoint in front 
> L10: It fronts any number of inference backends (vLLM, SGLang, llama.cpp, or any of 81 providers) behind one address: **
> L38: - **81 providers, and any OpenAI-compatible endpoint** — see below.

## 星数曲线

```mermaid
xychart-beta
    title "azrtydxb/Fastllm-proxy 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2027-01-01", "2027-01-02"]
    y-axis "stars" 108 --> 112
    line [109, 110, 111, 109, 110, 109, 110, 110]
```

2026-12-04 109 → 2027-01-02 110（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `2cf8662dd3f1` · [字段定义](../../DATASET.md)*
