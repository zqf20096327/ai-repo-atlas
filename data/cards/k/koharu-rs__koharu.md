# koharu-rs/koharu

⭐ 7,114 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/koharu-rs/koharu) · [官网](https://koharu.rs) · 个人维护 · 中文 README

**本地运行的 Rust 漫画翻译 GUI：检测/OCR/修复/翻译**

以 Rust 编写的漫画翻译桌面应用，提供本地优先工作流：对 PNG/JPEG/WebP/AVIF/JPEG XL、压缩包与 PDF 项目执行面板与气泡检测、OCR、生成式修复（inpainting）与 LLM 翻译，并支持校对与多语言排版。视觉模型与 LLM 在本机运行以保护数据隐私；翻译可切换本地 GGUF 推理或云端 BYOK 提供商。通过 winget/Homebrew 分发 Windows、macOS、Linux 预编译构建；GPU 加速支持 CUDA、ROCm/HIP、Metal 与 Vulkan，Vulkan 下部分模型回退 CPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测/OCR/修复/翻译四类模型可分别选择，支持页级与项目级流水线
- 本地 GGUF 推理与 OpenAI/Anthropic/DeepSeek 等云端 BYOK、Ollama/LM Studio 自托管端点
- 支持 CUDA、ROCm/HIP、Metal、Vulkan 四种硬件加速路径
- 导出 PNG/JPEG/WebP/AVIF/JPEG XL/CBZ/PDF/分层 PSD，附带 MCP server 供 AI agent 驱动

## 适用场景

- 把日文/中文/韩文漫画批量翻译为其他语言并保留分层编辑能力
- 本地离线处理漫画，避免图片数据上传到云端
- 使用 Photoshop 风格画布工具清理与重新排版译文

## 场景标签

`图像视频处理` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L13: Koharu introduces a local-first workflow for manga translation, utilizing the power of ML to automate the process. 
> L16: > Koharu runs its vision models and LLMs **locally** on your machine to keep your data private and secure.
> L29: - Local GGUF inference and hosted providers for LLM translation, including ChatGPT, GitHub Copilot, and Grok sign-i

## 星数曲线

```mermaid
xychart-beta
    title "koharu-rs/koharu 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 6746 --> 7147
    line [6779, 6798, 6812, 6830, 6850, 6862, 6872, 6884, 6894, 6899, 6912, 6922, 6929, 6946, 6957, 6970, 6985, 6993, 7005, 7025, 7037, 7043, 7054, 7074, 7104, 7114]
```

2026-11-22 6,779 → 2026-12-21 7,114（+335）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `78f0235434df` · [字段定义](../../DATASET.md)*
