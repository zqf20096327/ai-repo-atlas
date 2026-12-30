# Joel-Todd-Swarm-Mechanics/RustMesh

⭐ 7 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/Joel-Todd-Swarm-Mechanics/RustMesh) · [官网](https://github.com/Joel-Todd-Swarm-Mechanics/RustMesh/blob/main/docs/QUICKSTART.md) · 个人维护

**把多台 Windows/Linux/macOS 机器 GPU 汇聚为加密本地 LLM 集群**

纯 Rust 编写的分布式 GPU/显存池化运行时：将桌面机、家用服务器与 Apple Silicon 机器组成一个加密计算池，通过本地 OpenAI 兼容网关（127.0.0.1:11435）、编排 API 与内置 MCP server 对外服务。跨节点通信走 Mutual-Ed25519 QUIC，支持多机协作切分超单卡显存的大模型、带宽自适应 MoE、KV 共享与自愈监控；另提供原生 egui 桌面控制台（Studio）与无 GUI daemon。目标用户是在本地多机环境运行 LLM 推理的开发者与 homelab 用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 Windows/Linux/macOS 池化 GPU，Mutual-Ed25519 QUIC 加密传输
- OpenAI 兼容 API（/v1）+ 内置 MCP server（7 工具）
- 多机 ggml-rpc 协作切分与带宽自适应 MoE 冷热专家调度
- 原生 egui 桌面控制台与无 GUI daemon 两种运行方式

## 适用场景

- 把家里的多台电脑 GPU 合成一个本地 LLM 集群
- 在多张小显存卡上跑超过单卡容量的大模型
- 给 OpenAI 兼容 SDK 或编码 agent 提供本地推理端点
- 在无 GUI 服务器上以 daemon 方式跑集群节点

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Turn mixed desktops, homelab servers, laptops, and Apple Silicon Macs into one encrypted compute pool behind a singl
> L61: |**8**|**Multi-Engine Supervision, App Updates & Signed Multi-OS OTA**|Orchestrates `llama.cpp`, `Betelgeuse`, `Str

## 星数曲线

```mermaid
xychart-beta
    title "Joel-Todd-Swarm-Mechanics/RustMesh 星数(近 5 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 3 --> 8
    line [4, 5, 6, 7, 7]
```

2026-12-25 4 → 2026-12-30 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `7e5f1d099d9a` · [字段定义](../../DATASET.md)*
