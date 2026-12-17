# koharu-rs/koharu

⭐ 7,043 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/koharu-rs/koharu) · [官网](https://koharu.rs) · 个人维护 · 中文 README

**本地运行的漫画翻译桌面工具：检测、OCR、修复与 LLM 翻译**

以 Rust 编写的漫画翻译应用，提供本地优先工作流：对图像、压缩包和 PDF 中的漫画执行面板/气泡/文本检测与分割、OCR（日中韩英）、生成式修复去除原文，再以 LLM 翻译并完成文本排版渲染。视觉模型与 LLM 均可在本机运行以保持数据私密；翻译亦可接云端或自托管提供方。内置 Photoshop 风格 GPU 画布工具、校对流程、PSD/CBZ 等多格式导出，并提供 MCP server 供 AI agent 驱动工作流。提供 Windows/macOS/Linux 预编译安装包。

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

- 检测、OCR、修复、翻译流水线可按页/项目选择性执行
- 本地 GGUF 推理，也支持 OpenAI/Anthropic/DeepSeek 等云端与 Ollama/LM Studio 自托管提供方
- 支持 CUDA、ROCm/HIP、Metal、Vulkan 四种 GPU 加速
- MCP server 支持 agent 驱动的工作流

## 适用场景

- 把日文漫画自动翻译成中文等多语言版本
- 在本地离线处理漫画以保持数据私密
- 翻译后用内置画布工具手动排版与精修
- 通过 MCP 让 AI agent 批量执行翻译流程

## 场景标签

`图像视频处理` `OCR` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L13: Koharu introduces a local-first workflow for manga translation, utilizing the power of ML to automate the process. 
> L16: > Koharu runs its vision models and LLMs **locally** on your machine to keep your data private and secure.
> L29: - Local GGUF inference and hosted providers for LLM translation, including ChatGPT, GitHub Copilot, and Grok sign-i

## 星数曲线

```mermaid
xychart-beta
    title "koharu-rs/koharu 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 6660 --> 7077
    line [6694, 6720, 6750, 6755, 6779, 6798, 6812, 6830, 6850, 6862, 6872, 6884, 6894, 6899, 6912, 6922, 6929, 6946, 6957, 6970, 6985, 6993, 7005, 7025, 7037, 7043]
```

2026-11-18 6,694 → 2026-12-17 7,043（+349）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `218fd81ac47e` · [字段定义](../../DATASET.md)*
