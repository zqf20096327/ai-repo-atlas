# joshuaswarren/omarchy-cluster

⭐ 31 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/joshuaswarren/omarchy-cluster) · 个人维护

**把一个本地模型分片跑在多台 Mac/Linux 上，聚合为一个 OpenAI 兼容端点**

omarchy-cluster 在局域网内多台机器（macOS、Omarchy Linux 乃至 iPhone）上协同运行同一个本地模型：discover 经 mDNS 发现节点，probe 测量节点间链路并固定最快线路，place 检查模型能否放下，serve 为每个节点启动一个 pipeline rank 并在网关 :8020 提供 OpenAI 兼容端点。内存按节点各自持有层与 KV cache，不跨机池化。支持 mlx/llamacpp/sushi/joint 四种引擎，guard 监控内存阈值自动停机。README 提示拆分增加容量但降低速度，单机可容纳时应先单机运行。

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

- 跨机 pipeline 并行：各节点持有自己的层与 KV cache，内存不池化
- mDNS 发现、逐对链路测量与自动层分配
- 四种引擎：MLX（Metal/Vulkan）、llama.cpp RPC、Sushi、joint
- OpenAI 兼容端点、token 认证 agent、浏览器节点拓扑页

## 适用场景

- 模型放不进任何一台机器时，把层拆到多台 Mac/Linux 上运行
- 把家中多台 Apple Silicon 设备聚合成一个本地推理端点
- 跨 macOS 与 Linux 节点统一管理本地模型的启停与监控

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L20: omarchy-cluster runs one local model across the machines on your network: Macs on
> L22: decide which node runs which layers, and serve the cluster as one
> L35: |`--engine mlx` (default)|mlx-lm pipeline families: `deepseek_v2`/`v3`, `glm4_moe`, `glm4_moe_lite`, `ministral3`; 

## 星数曲线

```mermaid
xychart-beta
    title "joshuaswarren/omarchy-cluster 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-10", "2026-12-24", "2027-01-01"]
    y-axis "stars" 26 --> 32
    line [27, 29, 30, 31, 31]
```

2026-12-02 27 → 2027-01-01 31（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `84807e827e3e` · [字段定义](../../DATASET.md)*
