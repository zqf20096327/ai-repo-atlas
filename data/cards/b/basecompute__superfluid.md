# basecompute/superfluid

⭐ 57 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/basecompute/superfluid) · [官网](https://superfluid.sh) · 组织维护

**在自有硬件上运行 LLM 的分布式推理服务器**

用 Rust 编写的本地推理服务器：单机部署或多台机器组成集群作为同一服务端，由 head 进程持有 API 端点并按实测速度分配会话，节点各自持有完整模型副本。支持 llama.cpp、MLX、BaseRT 三种运行时，按模型文件类型自动选择，运行时在首次使用时从各自项目 release 安装。暴露 OpenAI、Anthropic、Ollama 兼容端点，提供会话持久化、共享 prompt 复用、worker 崩溃自动重启等机制。局限：不支持 KV cache 跨节点交换，每节点需装下完整模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 多机集群作为单一服务端，暴露 OpenAI/Anthropic/Ollama 兼容 API
- 支持 BaseRT、llama.cpp、MLX 运行时，模型文件类型决定运行时
- 交互请求可抢占 agent/批处理任务，会话在崩溃后可续传
- 混合硬件集群按实测速度自动分配负载，节点可带载加入/退出

## 适用场景

- 把多台 Mac/工作站组成私有推理集群供 coding agent 使用
- 在本地硬件上为 Claude Code、Codex、Cline 等工具提供统一端点
- 在混合 Apple/AMD/NVIDIA 设备上服务同一个模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Superfluid is an open-source server that runs LLMs on your own hardware. It serves a model from one machine, or from
> L14: - **Use one endpoint for the whole cluster.** Superfluid exposes OpenAI, Anthropic and Ollama compatible APIs. Exis
> L158: **The model file picks the runtime.** Each runtime is installed on first use from its own project's releases. Noth

## 星数曲线

```mermaid
xychart-beta
    title "basecompute/superfluid 星数(近 17 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 28 --> 59
    line [30, 31, 32, 33, 34, 36, 40, 41, 44, 47, 48, 52, 53, 55, 56, 57, 57]
```

2026-11-17 30 → 2026-12-16 57（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `08cc5d3fe186` · [字段定义](../../DATASET.md)*
