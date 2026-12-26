# spranab/contextcache

⭐ 22 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/spranab/contextcache) · [官网](https://github.com/spranab/contextcache) · 个人维护

**为 tool-calling LLM 应用缓存工具 KV 状态的中间件**

以服务形式运行的中间件：将工具 schema 一次性编译为 KV cache，按 SHA-256 内容寻址存盘，跨用户与会话复用，使请求只需对用户查询做后缀 prefill。提供两种后端：GPU 版基于 PyTorch/transformers 运行 Qwen3-8B，支持持久化磁盘缓存；CPU Orchestrator 基于 llama.cpp 运行 2B GGUF 模型做路由，参数抽取与回复合成交给外部 LLM（Ollama/Claude/OpenAI）。通过 HTTP API 提供 /v2/tools、/route、/v2/pipeline 等端点，并附浏览器管理面板。README 注明尚未发布到 PyPI，需从源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 工具 schema 一次编译为 KV cache，跨租户内容寻址共享
- GPU/CPU 双后端：PyTorch+transformers 或 llama.cpp (GGUF)
- 多租户 V2 端点与服务端 LLM 凭据管理（密钥不进网络）
- 置信度门控的路由-参数抽取-执行-合成完整流水线

## 适用场景

- 为多工具 agent 应用降低每次请求的工具 schema prefill 开销
- 自建 LLM 流水线的团队只取本地路由结果（route-only）
- 无 GPU 环境用 CPU Orchestrator 做工具路由与外部 LLM 合成

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: ContextCache is an open-source middleware that caches the KV states of tool definitions so they don't get recomputed
> L26: ContextCache compiles those tool schemas into a KV cache **once**, stores it on disk, and reuses it across all requ
> L176: The orchestrator is a standalone service that uses a small local model (Qwen3.5-2B, 4-bit GGUF) for fast tool rout

## 星数曲线

```mermaid
xychart-beta
    title "spranab/contextcache 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-27 22 → 2026-12-26 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `125c4f06f58a` · [字段定义](../../DATASET.md)*
