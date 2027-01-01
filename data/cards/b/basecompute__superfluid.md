# basecompute/superfluid

⭐ 66 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/basecompute/superfluid) · [官网](https://superfluid.sh) · 组织维护

**在自有硬件上运行 LLM 的分布式本地推理服务器**

用 Rust 编写的开源推理服务器，把一台或多台本地机器组织成一个推理服务：一台作 head 持有端点并调度，其余作为 node 加入并各持完整模型副本，按机器实测速度分配会话。支持 BaseRT、llama.cpp 与 MLX 三种运行时（按模型文件格式选择），暴露 OpenAI、Anthropic、Ollama 兼容 API，现有客户端与编码代理无需改动即可接入。内置会话日志持久化、worker 崩溃自重启、共享 prompt 复用与节点间加密通信。限制：每节点需装下完整模型，节点间不共享 KV 缓存。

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

- 多机组成单一端点的分布式推理集群（模型复制而非切分）
- OpenAI、Anthropic、Ollama 兼容 API，支持 llama.cpp/MLX/BaseRT 运行时
- 交互请求可抢占 agent 与批处理任务，会话在崩溃后可恢复
- 按机器实测速度自动分配负载，无需逐机配置

## 适用场景

- 用多台 Mac/工作站组建私有 AI 推理集群
- 给 Claude Code、Codex 等编码代理提供本地模型端点
- 在本地网络内以一个端点混合调度 Apple/AMD/NVIDIA 机器

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Superfluid is an open-source server that runs LLMs on your own hardware. It serves a model from one machine, or from
> L14: - **Use one endpoint for the whole cluster.** Superfluid exposes OpenAI, Anthropic and Ollama compatible APIs. Exis
> L15: - **Run different runtimes.** BaseRT, llama.cpp and MLX are supported. Each machine uses the runtime that suits its

## 星数曲线

```mermaid
xychart-beta
    title "basecompute/superfluid 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 38 --> 68
    line [40, 41, 44, 47, 48, 52, 53, 55, 56, 57, 58, 59, 62, 63, 65, 66]
```

2026-12-02 40 → 2027-01-01 66（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3b9946f2bfc8` · [字段定义](../../DATASET.md)*
