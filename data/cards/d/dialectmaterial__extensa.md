# dialectmaterial/extensa

⭐ 354 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/dialectmaterial/extensa) · 组织维护

**在 8GB 显卡上本地运行 35B 模型的推理服务器**

一个 C++20/CUDA 本地 LLM 推理引擎，单个无 Python 依赖的本地二进制，直接读取 Hugging Face safetensors 权重，将 Qwen4-35B-A3B 按三层内存层级放置于显存/主机内存/NVMe 并经 io_uring 流式加载。内置 serve 子命令同时提供 OpenAI /v1 与 Anthropic Messages API，附带 setup 工具为多个编码 agent 客户端写配置；支持 DFlash2 无损投机解码、INT4/INT8 KV 按需分页、LoRA 加载合并与 JSON Schema 语法约束。v1.0.0 单请求串行处理，并发排队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 C++20/CUDA 二进制，运行时零 Python，直接读 HF safetensors
- 同时提供 OpenAI /v1 与 Anthropic Messages API，内置 Pi/Claude Code/Codex CLI 等客户端配置写入
- 三层内存层级：专家驻留主机内存、嵌入表经 io_uring 从 NVMe 流式读取
- DFlash2 投机解码、弹性 KV 分页与空闲 100% 释放显存

## 适用场景

- 在 8GB 显存笔记本 GPU 上本地跑 35B MoE 模型供编码 agent 调用
- 为 Claude Code/Codex CLI 等客户端提供本地 OpenAI/Anthropic 兼容端点
- 长上下文（至 1M）本地推理与基准复现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: **Extensa** runs **Qwen4-35B-A3B** (~36 GB of active weights) on an **8 GB laptop GPU** (200+ tok/s single-stream c
> L79: Extensa ships a built-in zero-dependency setup helper for **Pi**, **Oh My Pi (`omp`)**, **Claude Code**, **Codex CL
> L88: Or connect any OpenAI (`/v1`) or Anthropic Messages client directly (these client env vars satisfy SDK key checks; 

## 星数曲线

```mermaid
xychart-beta
    title "dialectmaterial/extensa 星数(近 18 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 387
    line [16, 136, 188, 199, 206, 213, 223, 227, 231, 234, 240, 245, 246, 249, 251, 297, 344, 354]
```

2026-12-07 16 → 2026-12-26 354（+338）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `98614c9bbc4a` · [字段定义](../../DATASET.md)*
