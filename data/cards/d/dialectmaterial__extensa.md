# dialectmaterial/extensa

⭐ 354 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/dialectmaterial/extensa) · 组织维护

**让 8 GB 显存 GPU 本地运行 35B 模型并服务编码 agent 的推理引擎**

C++20/CUDA 编写的本地 LLM 推理引擎，单个原生二进制、运行时零 Python，直接读取 Hugging Face safetensors 权重，通过 VRAM/主机内存/NVMe 三级存储与 CPU+GPU 并行 MoE 解码，在 8 GB VRAM GPU 上运行约 36 GB 激活权重的 Qwen4-35B-A3B。内置 serve 命令提供 OpenAI 与 Anthropic 兼容 API，并带 setup 助手为多个编码 agent 客户端写配置。支持 LoRA 合并、JSON Schema 语法约束、空闲释放显存。GPU 性能数据来自单台笔记本，无 GPU CI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 8 GB VRAM GPU 上运行 35B 级 MoE 模型（三级存储 + io_uring NVMe 流式读取）
- 同一二进制提供 OpenAI /v1 与 Anthropic Messages API
- 内置 setup 助手为 Claude Code、Codex CLI、OpenCode、Pi、Oh My Pi 写入配置
- 支持 DFlash2 无损投机解码、LoRA 加载即合并、1M 弹性上下文

## 适用场景

- 低显存笔记本上本地运行大模型驱动编码 agent
- 把本地模型接到 Claude Code 或 Codex CLI 替代云端 API
- 需要本地 OpenAI/Anthropic 兼容接口的推理服务
- 长时间上下文（最高 1M）的本地推理任务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: **Extensa** runs **Qwen4-35B-A3B** (~36 GB of active weights) on an **8 GB laptop GPU** (200+ tok/s single-stream c
> L56: ./extensa serve ~/.local/share/models/qwen4-35b-a3b-nvfp4 \
> L73: Extensa ships a built-in zero-dependency setup helper for **Pi**, **Oh My Pi (`omp`)**, **Claude Code**, **Codex CL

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `28b54708bfc1` · [字段定义](../../DATASET.md)*
