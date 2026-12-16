# koharu-rs/koharu

⭐ 7,037 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/koharu-rs/koharu) · [官网](https://koharu.rs) · 个人维护 · 中文 README

**本地运行的漫画翻译桌面应用：检测、OCR、修补与 LLM 翻译**

用 Rust 编写的漫画翻译应用，采用 local-first 工作流：将对象检测、OCR、图像修补与 LLM 结合自动化翻译流程，视觉模型与语言模型默认在本机运行以保护数据隐私。支持 PNG/JPEG/WebP/AVIF/JPEG XL/PDF 等输入，提供页级/项目级的选择性流水线、校对、Photoshop 风格 GPU 画布工具、竖排 CJK 排版，以及 PSD/CBZ 等多层导出。翻译可走本地 GGUF 模型或云厂商 API。提供 Windows/macOS/Linux 安装包。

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

- 检测、分割、OCR 覆盖对话框、文本与音效，读取日/中/韩/英漫画文本
- 本地 GGUF 推理与托管厂商（OpenAI、Anthropic、Gemini 等 BYOK）双路径翻译
- 生成式修补去除原文并重建画面，GPU 画布提供套索/魔棒/仿制图章等工具
- 提供 MCP server 的 Agent 驱动工作流

## 适用场景

- 将日文漫画自动翻译并渲染成目标语言
- 翻译后用画布工具手动清理与排版
- 阅读平台画廊中查找系列并整章导入翻译

## 场景标签

`OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: Koharu introduces a local-first workflow for manga translation, utilizing the power of ML to automate the process. 
> L16: > Koharu runs its vision models and LLMs **locally** on your machine to keep your data private and secure.
> L29: - Local GGUF inference and hosted providers for LLM translation, including ChatGPT, GitHub Copilot, and Grok sign-i

## 星数曲线

```mermaid
xychart-beta
    title "koharu-rs/koharu 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 6650 --> 7072
    line [6685, 6694, 6720, 6750, 6755, 6779, 6798, 6812, 6830, 6850, 6862, 6872, 6884, 6894, 6899, 6912, 6922, 6929, 6946, 6957, 6970, 6985, 6993, 7005, 7025, 7037]
```

2026-11-17 6,685 → 2026-12-16 7,037（+352）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `4599bb6b6188` · [字段定义](../../DATASET.md)*
