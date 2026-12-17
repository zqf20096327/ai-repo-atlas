# InferMatrixLab/vllm-rlt

⭐ 251 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/InferMatrixLab/vllm-rlt) · 组织维护 · 中文 README

**面向循环语言模型的独立推理与服务引擎**

vllm-rlt 是面向循环语言模型的独立推理与服务引擎：以 Stage/Loop 架构调度单个循环层，让不同深度的请求共享批次；提供 wavefront chunked prefill、实验性 token 级解码流水线、深度感知分页 KV cache、固定深度与 Ouro 早退门控等执行方式。接口包括 Python API、CLI 与 OpenAI 兼容 completions 端点（无 chat-completions）。引擎组织受 vLLM 启发但独立运行，无需安装 vLLM。v0.2.0 为研究/评估里程碑，服务器无内置鉴权与 TLS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Stage/Loop 架构实现循环级连续批处理（CDB）
- 深度感知分页 KV cache，支持 LAST_EXITED/SHARED 布局与前缀复用
- Python API、CLI 与 OpenAI 兼容 streaming completions 端点
- 支持 Ouro、Huginn、Nanbeige 等模型，CUDA/Ascend 平台

## 适用场景

- 为循环/looped transformer 模型提供推理服务
- 研究不同循环深度请求共享批次的调度机制
- 复现论文中连续深度批处理方法的实验

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L36: **vllm-rlt** is a standalone inference and serving engine for **recurrent
> L39: to finish. Its engine organization is inspired by vLLM, but it runs independently
> L80: - **Offline and online use:** Python API, CLI, and a streaming

## 星数曲线

```mermaid
xychart-beta
    title "InferMatrixLab/vllm-rlt 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 224 --> 253
    line [227, 226, 229, 231, 235, 237, 238, 240, 241, 244, 248, 249, 251, 251]
```

2026-11-18 227 → 2026-12-17 251（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `2372238e71ba` · [字段定义](../../DATASET.md)*
