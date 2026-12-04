# Mesh-LLM/mesh-llm

⭐ 4,288 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/Mesh-LLM/mesh-llm) · [官网](http://meshllm.cloud/) · 组织维护

**跨机器聚合 GPU/内存的分布式 LLM 推理网络**

将多台机器的 GPU 与内存池化，对外暴露统一的 OpenAI 兼容 API（端口 9337）。节点可动态加入，由 mesh 决定模型本地运行、路由到对等节点，或使用 Skippy stage splits 运行单机放不下的大模型。传输用 QUIC 端到端加密，通过 Nostr 做公开发现，支持邀请 token 加入私有 mesh；提供 web 控制台、插件系统（支付、Flash-MoE、MoA 委员会等）与 agent 工具集成命令。支持 GGUF 直接加载、模型 mesh 自动选择（model: "mesh"）。发布版覆盖 Apple Silicon/Linux/Windows 多平台及 CUDA/ROCm/Vulkan 后端。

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

- 跨节点池化算力，暴露单一 OpenAI 兼容 /v1 API
- QUIC 端到端加密传输与 Nostr 公开发现、邀请 token 准入
- Skippy stage splits 支持单机放不下的大模型分层加载
- 支持 72 个 P0/P1 模型家族（Qwen、Llama、DeepSeek、GLM 等）及多模态 split serving

## 适用场景

- 把家里多台机器的 GPU 拼起来跑大模型
- 和朋友们组成私有/公开 mesh 共享推理算力
- 通过 LN 支付插件对外提供付费推理服务
- 给 Claude Code/Goose 等 agent 提供本地模型后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Mesh LLM pools GPUs and memory across machines and exposes the result as one
> L15: adds peer discovery, transport, routing, plugins and the console around the
> L122: - **Mesh routing.** Every node exposes the same `/v1` API. Requests are routed

## 星数曲线

```mermaid
xychart-beta
    title "Mesh-LLM/mesh-llm 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 3478 --> 4361
    line [3703, 3747, 3551, 3985, 4034, 4070, 4094, 4099, 4107, 4123, 4138, 4151, 4163, 4172, 4181, 4189, 4198, 4212, 4225, 4231, 4235, 4243, 4251, 4264, 4274, 4288]
```

2026-11-01 3,703 → 2026-12-04 4,288（+585）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `a3c7d63e7ba3` · [字段定义](../../DATASET.md)*
