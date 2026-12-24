# dialectmaterial/extensa

⭐ 297 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/dialectmaterial/extensa) · 组织维护

**在 8GB 显存 GPU 上运行 35B 模型的本地推理引擎，提供 OpenAI/Anthropic API**

以单个 C++20/CUDA 原生二进制运行 Qwen4-35B-A3B（NVFP4 格式，直接读取 Hugging Face safetensors，无需 GGUF 转换），通过三级内存层次（VRAM 热专家、pinned 主存、NVMe io_uring 流式读取）与 DFlash2 无损推测解码实现低显存占用下的推理。本地 serve 进程同时暴露 OpenAI Chat/Responses 与 Anthropic Messages 端点，支持流式 tool calls、JSON Schema 约束、LoRA 加载与最多 1M 上下文；空闲后释放全部 VRAM。仅覆盖 Linux 与 Windows，GPU 数据来自单台笔记本（README 自述无 GPU CI）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制、运行时零 Python，直接读取 Hugging Face safetensors
- 同时提供 OpenAI /v1 与 Anthropic Messages API 端点及流式 tool calls
- NVMe io_uring 流式专家读取与 INT4/INT8 按需分页 KV，上下文可扩展至 1M
- 内置为 Pi/Oh My Pi/Claude Code/Codex CLI/OpenCode 写配置的 setup 助手

## 适用场景

- 在 8GB 显存笔记本 GPU 上本地运行 35B 级模型
- 为本地 coding agent 提供兼容 OpenAI/Anthropic 格式的本地后端
- 需要长上下文（470K–1M）与 JSON Schema 受限输出的本地推理场景

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L10: **Extensa** runs **Qwen4-35B-A3B** (~36 GB of active weights) on an **8 GB laptop GPU** at **200+ tok/s**, straight
> L71: Or connect any OpenAI (`/v1`) or Anthropic Messages client directly:

## 星数曲线

```mermaid
xychart-beta
    title "dialectmaterial/extensa 星数(近 16 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 325
    line [16, 136, 188, 199, 206, 213, 223, 227, 231, 234, 240, 245, 246, 249, 251, 297]
```

2026-12-07 16 → 2026-12-24 297（+281）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `308fc96313dc` · [字段定义](../../DATASET.md)*
