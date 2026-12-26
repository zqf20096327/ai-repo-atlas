# seanyourhighness/L0xRE-Runtime

⭐ 64 · Cuda · 推送 2026-12-25 · [GitHub](https://github.com/seanyourhighness/L0xRE-Runtime) · [官网](https://github.com/seanyourhighness/L0xRE-Runtime/releases/latest) · 个人维护

**在 NVIDIA RTX GPU 上本地运行 Qwen 等模型的推理运行时**

基于上游 llama.cpp 的本地推理运行时，通过引导式安装器在 Windows/Linux 上部署自包含构建（捆绑 CUDA 13.3 与编译器运行时），提供 Inkling、Qwen4、Muse Glimmer 1.5、Qwen3.8 27B 等模型的分档 profile（512K/1M 上下文、按显存分级），内置 OpenAI 兼容服务器与 WebUI，支持 DFlash2 投机解码与按需视觉。对上游改动使用 L0XRE-HOOK 标记并按周 rebase。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容本地服务器（127.0.0.1:8080/v1）与内置 WebUI
- 512K/1M 上下文 profile，按 VRAM 8/12/16/24 GB 分档
- DFlash2 投机解码与全 profile 视觉支持
- 自包含归档，无需单独安装 CUDA Toolkit

## 适用场景

- 在 RTX 30/40/50 系列 GPU 上离线运行大语言模型
- 为本地应用提供 OpenAI 兼容 API 端点
- 低显存（8-12 GB）环境下运行量化模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Run **Inkling**, **Qwen4**, **Muse Glimmer 1.5**, and **Qwen3.8 27B** on your own NVIDIA RTX GPU. The guided install
> L19: Starting in `v0.2.0`, L0xRE ships from the cleaned-up `l0xre-next` architecture built directly on upstream `llama.c
> L73: Leave the launcher running. Once the model loads, open the built-in WebUI at http://127.0.0.1:8080/ (pass `-- --no-

## 星数曲线

```mermaid
xychart-beta
    title "seanyourhighness/L0xRE-Runtime 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 47 --> 65
    line [48, 51, 52, 53, 54, 64]
```

2026-12-14 48 → 2026-12-26 64（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `263902c0f718` · [字段定义](../../DATASET.md)*
