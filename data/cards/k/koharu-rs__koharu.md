# koharu-rs/koharu

⭐ 7,175 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/koharu-rs/koharu) · [官网](https://koharu.rs) · 个人维护 · 中文 README

**本地优先的机器学习漫画翻译桌面应用**

以 Rust 编写的漫画翻译应用，本地运行视觉模型与 LLM，流程覆盖检测、OCR、图像修补与翻译渲染。支持 PNG/JPEG/WebP/AVIF/JPEG XL、压缩包与 PDF 输入，可读取日中韩英文本，导出多种格式与分层 PSD；提供 Photoshop 风格 GPU 画布工具、校对、阅读器，并通过 MCP server 支持 AI agent 工作流。翻译可用本地 GGUF 模型或托管 API（BYOK），亦可接入 Ollama、LM Studio 等自托管端点。Windows/macOS/Linux 提供发行包。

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

- 本地运行视觉模型与 LLM，数据不出本机
- 检测/OCR/翻译/修补流水线可按页或按项目选择性执行
- GPU 画布提供 Lasso、Magic Wand、Clone Stamp 及笔压支持
- MCP server 支持 agent 驱动的工作流

## 适用场景

- 把日文漫画批量翻译为多语言版本
- 翻译后用画布工具清理与排版再交付
- 在内网或离线环境用本地模型翻译而不上传图片

## 场景标签

`图像视频处理` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L13: Koharu introduces a local-first workflow for manga translation, utilizing the power of ML to automate the process. 
> L29: - Local GGUF inference and hosted providers for LLM translation, including ChatGPT, GitHub Copilot, and Grok sign-i

## 星数曲线

```mermaid
xychart-beta
    title "koharu-rs/koharu 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 6818 --> 7207
    line [6850, 6862, 6872, 6884, 6894, 6899, 6912, 6922, 6929, 6946, 6957, 6970, 6985, 6993, 7005, 7025, 7037, 7043, 7054, 7074, 7104, 7114, 7131, 7141, 7153, 7165, 7175]
```

2026-11-27 6,850 → 2026-12-26 7,175（+325）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a74aa43e74fa` · [字段定义](../../DATASET.md)*
