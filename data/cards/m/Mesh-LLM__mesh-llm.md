# Mesh-LLM/mesh-llm

⭐ 4,358 · Rust · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/Mesh-LLM/mesh-llm) · [官网](http://meshllm.cloud/) · 组织维护

**跨机器共享 GPU 运行 LLM 的去中心化网格推理服务**

Mesh LLM 将多台机器的 GPU 与内存池化，通过 QUIC/Iroh 加密点对点传输与 Nostr 公开发现组成网格，对外暴露单一的 OpenAI 兼容 API（默认端口 9337）。单机可跑模型则本地服务，否则路由到对等节点，或以 Skippy 分段执行加载超出单机容量的模型。推理引擎 Skippy 位于独立仓库，本仓库包含主机、控制台、网站与 SDK。提供安装脚本、Homebrew、系统包与源码构建，支持自动模型选择与插件扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多节点网格路由，统一暴露 OpenAI 兼容 /v1 API
- QUIC 端到端加密的节点间传输与 Nostr 公开发现
- Skippy 分段执行支持超过单机容量的大模型
- 模型名设为 mesh 时按能力自动选择可用模型

## 适用场景

- 在没有单机可容纳大模型时跨机器分段运行
- 私下或公开共享闲置算力为 agent 提供推理
- 自建邀请制私有网格供团队调用
- 用 ln-payments 插件对外提供付费推理获取收益

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Mesh LLM pools GPUs and memory across machines and exposes the result as one
> L15: adds peer discovery, transport, routing, plugins and the console around the
> L123: - **Mesh routing.** Every node exposes the same `/v1` API. Requests are routed

## 星数曲线

```mermaid
xychart-beta
    title "Mesh-LLM/mesh-llm 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 4100 --> 4381
    line [4123, 4138, 4151, 4163, 4172, 4181, 4189, 4198, 4212, 4225, 4231, 4235, 4243, 4251, 4264, 4274, 4288, 4294, 4302, 4305, 4333, 4344, 4351, 4354, 4358]
```

2026-11-15 4,123 → 2026-12-14 4,358（+235）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `e90d241f61d8` · [字段定义](../../DATASET.md)*
