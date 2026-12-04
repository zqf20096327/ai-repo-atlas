# Mesh-LLM/mesh-llm

⭐ 4,288 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/Mesh-LLM/mesh-llm) · [官网](http://meshllm.cloud/) · 组织维护

**把多台机器的 GPU/内存组成网格，对外暴露一个 OpenAI 兼容 API**

Mesh LLM 将跨机器的 GPU 与内存池化为一个网格，统一暴露 OpenAI 兼容 API（默认 localhost:9337/v1）。它负责节点发现、传输（QUIC/Iroh 加密）、路由、插件与 Web 控制台；模型管理、原生推理与拆分执行由其姊妹仓库 Skippy 承担。支持单机本地推理、路由到对等节点、以及超单机容量的阶段拆分执行，发布网格经 Nostr 发现或邀请令牌加入。提供安装脚本、Homebrew/系统包/便携归档安装与 just 源码构建。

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

- 跨机器池化 GPU/内存，暴露 OpenAI 兼容 /v1 API
- 节点间 QUIC 端到端加密传输，Nostr 公开发现与邀请令牌加入
- Skippy 阶段拆分运行超单机容量的大模型
- 插件机制：ds4、Flash-MoE SSD 后端、支付插件、Mixture-of-Agents 等

## 适用场景

- 在局域网多台机器上聚合算力跑单个大模型
- 给本地 agent（Goose/Claude Code 等）提供 OpenAI 兼容端点
- 公开或私密共享算力，通过付费推理获取收益

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Mesh LLM pools GPUs and memory across machines and exposes the result as one
> L6: OpenAI-compatible API at `http://localhost:9337/v1`. Start one node, add more
> L123: - **Mesh routing.** Every node exposes the same `/v1` API. Requests are routed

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b7fdb25bae53` · [字段定义](../../DATASET.md)*
