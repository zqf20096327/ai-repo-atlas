# joshuaswarren/omarchy-cluster

⭐ 30 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/joshuaswarren/omarchy-cluster) · 个人维护

**把一个本地模型跨多台 Mac/Linux 分片运行，暴露 OpenAI 兼容端点**

跨机器分布式本地推理编排工具：通过 mDNS 发现局域网内节点，测量节点间路由速度，按内存预算决定各节点承载的模型层，以 pipeline 方式分片运行一个模型，并在网关机 :8020 端口提供 OpenAI 兼容端点。支持 MLX（macOS Metal / Linux Vulkan）、llama.cpp RPC、Sushi 等引擎，内存按节点独立保留、不跨机池化。README 明确说明分片以速度换容量，单机能装下模型时应优先单机。提供 discover/probe/place/serve/stop/guard/status 等 CLI 命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 macOS/omarchy Linux/iPhone 节点分片运行单一模型，暴露一个 OpenAI 兼容端点
- 节点互测路由并锁定最快有线链路，Wi-Fi 与 overlay 路由探测但不用于 decode
- 内存按节点独立保留：各机器持有自己的层与 KV cache，不跨机池化
- 带 token 鉴权的节点 agent、TLS 证书固定与内存安全阈值守卫

## 适用场景

- 一个模型在单台机器内存放不下时跨多台自有设备分片运行
- 在局域网内把多台 Apple Silicon 机器组成一个推理端点供调用
- 在 Omarchy Linux 上通过 Vulkan 后端运行 MLX 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L20: omarchy-cluster runs one local model across the machines on your network: Macs on
> L22: decide which node runs which layers, and serve the cluster as one
> L23: OpenAI-compatible endpoint on :8020. Memory stays per node: each machine holds

## 星数曲线

```mermaid
xychart-beta
    title "joshuaswarren/omarchy-cluster 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-06", "2026-12-10", "2026-12-21"]
    y-axis "stars" 24 --> 31
    line [25, 27, 29, 30, 30]
```

2026-11-22 25 → 2026-12-21 30（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `014144dedc28` · [字段定义](../../DATASET.md)*
