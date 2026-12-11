# Mesh-LLM/mesh-llm

⭐ 4,344 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Mesh-LLM/mesh-llm) · [官网](http://meshllm.cloud/) · 组织维护

**将多台机器的 GPU/内存组网为统一 OpenAI 兼容 API 的分布式 LLM 运行时**

Mesh LLM 把跨机器的 GPU 与内存汇聚为单一 OpenAI 兼容 API（默认 localhost:9337），由路由决定模型在本机、路由到对等节点或以 Skippy 阶段切分方式运行超大模型。节点发现基于 Nostr，传输使用 QUIC 加密，支持公开 mesh、邀请加入、GGUF 直接加载、自动模型选择及支付插件。覆盖模型管理、推理引擎的 Skippy 独立仓库，本仓库包含 host、控制台与 SDK。提供 macOS/Linux/Windows 安装包，CPU 与 Metal/CUDA/ROCm/Vulkan 运行时。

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

- 跨节点组网并通过统一 /v1 OpenAI 兼容 API 路由请求
- Skippy 阶段切分运行超出单机容量的模型（层范围分片）
- QUIC 端到端加密对等传输与 Nostr 公开发现/邀请加入
- 支持 Qwen/Llama/Gemma/DeepSeek 等 72 个 P0/P1 家族的 GGUF 运行

## 适用场景

- 把家里多台设备的算力拼起来跑一个本地 LLM 服务
- 通过邀请 token 与朋友组成私有推理 mesh
- 以本地 API 后端接入 Goose/OpenCode/Claude Code 等 agent 工具
- 单机装不下的大模型用切分方式分节点加载

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Mesh LLM pools GPUs and memory across machines and exposes the result as one
> L123: - **Mesh routing.** Every node exposes the same `/v1` API. Requests are routed
> L15: adds peer discovery, transport, routing, plugins and the console around the

## 星数曲线

```mermaid
xychart-beta
    title "Mesh-LLM/mesh-llm 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 4069 --> 4369
    line [4094, 4099, 4107, 4123, 4138, 4151, 4163, 4172, 4181, 4189, 4198, 4212, 4225, 4231, 4235, 4243, 4251, 4264, 4274, 4288, 4294, 4302, 4305, 4333, 4344, 4344]
```

2026-11-12 4,094 → 2026-12-11 4,344（+250）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `bcc06651fbe5` · [字段定义](../../DATASET.md)*
