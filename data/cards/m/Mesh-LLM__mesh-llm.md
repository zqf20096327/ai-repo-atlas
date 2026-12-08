# Mesh-LLM/mesh-llm

⭐ 4,333 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/Mesh-LLM/mesh-llm) · [官网](http://meshllm.cloud/) · 组织维护

**跨机器共享 GPU 组成分布式 LLM 推理网格，统一 OpenAI 兼容 API**

将多台机器的 GPU 与内存汇集为一个 mesh，对外在本地 9337 端口暴露 OpenAI 兼容 API；路由层决定模型在本机运行、转发给对等节点，或以 Skippy stage split 方式分段加载超大模型。节点间经 QUIC 加密传输，公开 mesh 通过 Nostr 发现，也支持邀请 token 组建私有 mesh。本仓库仅含 host、控制台与 SDK，模型管理与原生推理由独立的 Skippy 仓库提供。安装走官方脚本/Homebrew/系统包，也可用 just 从源码构建。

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

- 跨节点汇集 GPU/内存，暴露统一 OpenAI 兼容 /v1 API
- Skippy stage split 分段加载单机放不下的大模型
- QUIC 端到端加密的节点传输与 Nostr 公开发现/邀请 token 私有 mesh
- 模型名填 mesh 可自动选择兼容模型，含可选 Mixture-of-Agents 插件

## 适用场景

- 在家用设备间共享算力跑本地大模型
- 公开或私有 mesh 中对外提供付费推理服务
- 用 Goose/Claude Code 等客户端接入本地 mesh API

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Mesh LLM pools GPUs and memory across machines and exposes the result as one
> L6: OpenAI-compatible API at `http://localhost:9337/v1`. Start one node, add more
> L123: - **Mesh routing.** Every node exposes the same `/v1` API. Requests are routed
> L194: MeshLLM runs models on Skippy, its

## 星数曲线

```mermaid
xychart-beta
    title "Mesh-LLM/mesh-llm 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3953 --> 4337
    line [3985, 4034, 4070, 4094, 4099, 4107, 4123, 4138, 4151, 4163, 4172, 4181, 4189, 4198, 4212, 4225, 4231, 4235, 4243, 4251, 4264, 4274, 4288, 4294, 4302, 4305, 4305]
```

2026-11-08 3,985 → 2026-12-08 4,305（+320）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `24d091bd1737` · [字段定义](../../DATASET.md)*
