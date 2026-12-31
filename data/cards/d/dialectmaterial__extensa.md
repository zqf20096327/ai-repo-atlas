# dialectmaterial/extensa

⭐ 427 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/dialectmaterial/extensa) · 个人维护

**在 8GB 显卡上本地运行 35B 模型的推理引擎**

Extensa 是一个 C++20/CUDA 单二进制 LLM 推理引擎，无需 Python 运行时，直接读取 Hugging Face safetensors 权重（Qwen4-35B-A3B），通过三级内存层次（VRAM/主机内存/NVMe 流式读取）和 DFlash2 投机解码，在 8 GB VRAM GPU 上运行约 36 GB 权重的模型。对外提供 OpenAI、Anthropic、Gemini 兼容 API，内置为 Pi、Oh My Pi、Claude Code、Codex CLI、OpenCode 等编码代理的配置助手。Linux 提供预编译二进制，Windows 需 MSVC 从源码构建；v1.0.0 同一时刻仅处理一个推理请求。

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

- 三级内存层次：VRAM + 主机 RAM + io_uring NVMe 流式读取（Windows 为 IOCP）
- DFlash2 无损投机解码与 NVFP4 Tensor Core 专家计算
- 对外提供 OpenAI (/v1)、Anthropic Messages、Gemini 三种 API
- 内置零依赖 setup 命令为 5 种编码代理写配置

## 适用场景

- 在 8 GB 显存笔记本 GPU 上本地运行 35B 级 MoE 模型
- 为 Claude Code / Codex 等 CLI 编码代理提供本地推理后端
- 需要暴露 OpenAI/Anthropic/Gemini 兼容接口的本地推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: **Extensa** runs **Qwen4-35B-A3B** (~36 GB of active weights) on an **8 GB laptop GPU** (200+ tok/s single-stream c
> L118: - **Three-tier memory hierarchy:** Packs dense layers, DFlash2, KV cache, and up to `3,411` hot MoE experts into `
> L122: - **Cross-generation NVIDIA & native OS support:** Runs from Pascal (`sm_61`) through Blackwell (`sm_120a`/`sm_121

## 星数曲线

```mermaid
xychart-beta
    title "dialectmaterial/extensa 星数(近 22 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 468
    line [16, 136, 188, 199, 206, 213, 223, 227, 231, 234, 240, 245, 246, 249, 251, 297, 344, 354, 362, 374, 418, 427]
```

2026-12-07 16 → 2026-12-31 427（+411）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f3b4af5d212d` · [字段定义](../../DATASET.md)*
