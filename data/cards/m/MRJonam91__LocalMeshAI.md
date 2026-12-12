# MRJonam91/LocalMeshAI

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-11-07 · [GitHub](https://github.com/MRJonam91/LocalMeshAI) · 个人维护

**局域网 AI 推理的 mesh 路由与负载均衡网关**

零运行时依赖的 CLI 工具，在局域网内聚合 Ollama、llama.cpp、vLLM 等推理节点，暴露统一的 OpenAI 兼容网关（默认 11435 端口）。通过 EMA 持续测量各节点往返延迟，按 lowest-latency、tier-aware、priority-fallback、least-connections 四种策略路由请求；主节点宕机或返回 5xx 时在流开始前重新派发请求实现热故障转移。提供节点扫描、可复现的故障注入基准测试命令。需 Node ≥ 22。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容网关：客户端无需修改端点即可接入多节点
- EMA 延迟感知路由与 4 种路由策略（含 GPU 分层 tier-aware）
- 流开始前的透明热故障转移，基准测试显示故障切换零请求丢失
- 节点发现扫描与内置故障注入基准试验（localmesh trial）

## 适用场景

- 家庭实验室/办公局域网内多台机器的本地模型统一接入
- 主 GPU 工作站重启或休眠时客户端请求不中断
- 并发推理负载在多个节点间分配

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: > **Zero-dependency local mesh router & load balancer for LAN AI inference:** aggregate Ollama, llama.cpp, and vLLM
> L25: 1. Exposes an unified **OpenAI-compatible gateway** at `http://localhost:11435/v1`.
> L69: ### Supported Routing Strategies:

## 星数曲线

```mermaid
xychart-beta
    title "MRJonam91/LocalMeshAI 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `abae233d8743` · [字段定义](../../DATASET.md)*
