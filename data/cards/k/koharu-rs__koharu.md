# koharu-rs/koharu

⭐ 6,912 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/koharu-rs/koharu) · [官网](https://koharu.rs) · 个人维护

**本地方案漫画翻译桌面应用：检测、OCR、修复与 LLM 翻译一体化**

用 Rust 编写的漫画翻译工具，采用 local-first 工作流，在本机运行视觉模型与 LLM。流程覆盖面板/气泡/文本检测分割、日中韩英 OCR、生成式修复去除原文、LLM 翻译与校对、GPU 画布手动排版，并支持 PNG/CBZ/PDF/PSD 导出。翻译可走本地 GGUF 模型或托管 API；提供 MCP server 供 AI agent 驱动流程。通过 WinGet/Homebrew/安装包分发，开发构建需 Rust、Bun 与 LLVM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测、OCR、翻译、修复可按页或项目选择性执行
- 本地 GGUF 推理与托管 LLM API（BYOK）双路径
- 支持 CUDA/ROCm/Metal/Vulkan 硬件加速
- 内置 MCP server，可由 AI agent 驱动工作流

## 适用场景

- 将日文漫画批量翻译为中文或其他语言并导出 CBZ/PDF
- 翻译后用 GPU 画布手动调整文本排版与修复效果
- 通过 MCP 让 AI agent 自动化整本翻译流程

## 场景标签

`图像视频处理` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L13: Koharu introduces a local-first workflow for manga translation, utilizing the power of ML to automate the process. 
> L29: - Local GGUF inference and hosted providers for LLM translation, including ChatGPT and Grok sign-in
> L39: Koharu supports CUDA on Windows and Linux, ROCm / HIP on x86-64 Windows and Linux, Metal on Apple silicon, and Vulk

## 星数曲线

```mermaid
xychart-beta
    title "koharu-rs/koharu 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 6434 --> 6955
    line [6552, 6565, 6477, 6617, 6631, 6642, 6653, 6658, 6667, 6674, 6685, 6694, 6720, 6750, 6755, 6779, 6798, 6812, 6830, 6850, 6862, 6872, 6884, 6894, 6899, 6912]
```

2026-11-01 6,552 → 2026-12-04 6,912（+360）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `2d4fcb9fe575` · [字段定义](../../DATASET.md)*
