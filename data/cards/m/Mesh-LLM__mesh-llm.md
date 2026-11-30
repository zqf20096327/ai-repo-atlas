# Mesh-LLM/mesh-llm

⭐ 4,251 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/Mesh-LLM/mesh-llm) · [官网](http://meshllm.cloud/) · 组织维护

**跨机器聚合 GPU/内存的分布式 LLM 推理网络，暴露 OpenAI 兼容 API**

Mesh 将多台机器的 GPU 与内存池化为一个 mesh 节点网络：单机放得下的模型本地服务，放不下的用 Skippy 阶段拆分到多节点执行；所有节点暴露统一的 OpenAI 兼容 /v1 API，按 model 字段路由到可服务的节点。节点间用 QUIC 端到端加密传输，通过 Nostr 公开发现 mesh 或邀请令牌加入，支持发布付费推理的插件。安装脚本/brew/包管理器分发预编译多后端 bundle，源码构建需 just、cmake、Rust、Node.js 24 等。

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

- 多节点池化 GPU/内存，输出统一 OpenAI 兼容 API（localhost:9337/v1）
- Skippy 阶段拆分运行单机放不下的大模型，QUIC 端到端加密节点通信
- 追踪 llama.cpp 家族 parity，认证 89 行 GGUF 模型家族（Qwen/Llama/DeepSeek/GLM 等）
- 插件体系：ds4 模型、Flash-MoE SSD 后端、闪电网络付费推理

## 适用场景

- 把局域网多台机器的算力拼起来跑一个大模型
- 给本地 agent（Goose/Claude Code/OpenCode）提供自托管推理端点
- 发布或加入公共 mesh 分担推理负载
- 无需组网时单进程直接服务本地 GGUF 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Mesh LLM pools GPUs and memory across machines and exposes the result as one
> L6: OpenAI-compatible API at `http://localhost:9337/v1`. Start one node, add more
> L15: adds peer discovery, transport, routing, plugins and the console around the

## 星数曲线

```mermaid
xychart-beta
    title "Mesh-LLM/mesh-llm 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 3481 --> 4321
    line [3558, 3590, 3633, 3676, 3703, 3747, 3551, 3985, 4034, 4070, 4094, 4099, 4107, 4123, 4138, 4151, 4163, 4172, 4181, 4189, 4198, 4212, 4225, 4231, 4235, 4243, 4251]
```

2026-10-28 3,558 → 2026-11-30 4,251（+693）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `83110ca4f93c` · [字段定义](../../DATASET.md)*
