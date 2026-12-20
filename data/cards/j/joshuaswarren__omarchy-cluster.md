# joshuaswarren/omarchy-cluster

⭐ 30 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/joshuaswarren/omarchy-cluster) · 个人维护

**把一个本地模型拆分到多台 Mac/Linux 上聚合为一个 OpenAI 兼容端点**

在局域网内多台机器（macOS、Omarchy Linux、iPhone）上运行同一个本地模型：通过 mDNS 发现节点、测量节点间路由、按各机内存规划层分配，以流水线方式启动各节点 rank，在网关 8020 端口提供 OpenAI 兼容端点。各节点持有自己的层与 KV cache，不做跨机内存池化；提供 llama.cpp/MLX/Sushi 等多种引擎，带内存守护、token 鉴权与 TLS 节点代理。适用场景是模型放不进单机内存的用户；README 明确拆分会以速度换容量。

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

- 跨机流水线切分单一模型，聚合为一个 OpenAI 兼容端点（:8020）
- mDNS 发现、节点间测速并固定最快路由的自动放置机制
- 支持 MLX（Metal/Vulkan）、llama.cpp RPC、Sushi、joint 四种引擎
- 节点代理 TLS+token 认证、内存阈值自动停机

## 适用场景

- 想跑的模型超出任何一台现有机器的内存
- 把家里闲置的几台 Mac/Linux 组成推理集群
- 局域网内为多个客户端提供统一的本地模型 API

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L20: omarchy-cluster runs one local model across the machines on your network: Macs on
> L22: decide which node runs which layers, and serve the cluster as one
> L49: plans, launches one pipeline rank per node through its token-authed agent, and

## 星数曲线

```mermaid
xychart-beta
    title "joshuaswarren/omarchy-cluster 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-12-06", "2026-12-10", "2026-12-20"]
    y-axis "stars" 24 --> 31
    line [25, 27, 29, 30, 30]
```

2026-11-21 25 → 2026-12-20 30（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b60a27b5bcd8` · [字段定义](../../DATASET.md)*
