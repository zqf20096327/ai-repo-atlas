# joshuaswarren/omarchy-cluster

⭐ 31 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/joshuaswarren/omarchy-cluster) · 个人维护

**把一个本地模型拆到多台 Mac/Linux 机器上，合成一个 OpenAI 兼容端点**

omarchy-cluster 在局域网内多台机器（macOS Mac、Omarchy Linux Mac、iPhone）上运行同一个本地模型：通过 mDNS 发现节点、测量节点间链路速度、按各机内存容量分配模型层与 KV cache，以流水线方式并行推理，并在网关机的 :8020 提供一个 OpenAI 兼容端点。支持 MLX、llama.cpp RPC、Sushi 等引擎。安装为每节点一条 Python/pip 命令；文档说明均分节点可显著降低解码速度，且网关与引擎走未加密 HTTP，定位为可信局域网（homelab）场景。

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

- 跨机器流水线并行：各节点只持有自己的层和 KV cache，不汇聚内存
- mDNS 发现 + 链路测量 + 自动层分配（place/serve/probe 命令）
- 四种引擎：MLX（默认）、llama.cpp RPC、Sushi EXL3、双 llama-server joint
- 节点 agent 走 TLS + 令牌认证，附实测吞吐数据与 receipts

## 适用场景

- 本地大模型超出单机内存时拆分到多台 Mac 运行
- 在家庭局域网把闲置 Mac 组成推理集群
- 给局域网内应用提供一个 OpenAI 兼容的本地推理端点

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L20: omarchy-cluster runs one local model across the machines on your network: Macs on
> L22: decide which node runs which layers, and serve the cluster as one
> L91: - Sampling: The gateway accepts `temperature` (0-2), `top_p` (0-1] and an integer `seed`; 0 is greedy; absent is gr

## 星数曲线

```mermaid
xychart-beta
    title "joshuaswarren/omarchy-cluster 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-10", "2026-12-24", "2026-12-26"]
    y-axis "stars" 26 --> 32
    line [27, 29, 30, 31, 31]
```

2026-11-27 27 → 2026-12-26 31（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `38f82d3618f0` · [字段定义](../../DATASET.md)*
