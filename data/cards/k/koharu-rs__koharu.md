# koharu-rs/koharu

⭐ 7,165 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/koharu-rs/koharu) · [官网](https://koharu.rs) · 个人维护

**给漫画读者/汉化者的本地 AI 漫画翻译桌面应用**

Rust 编写的漫画翻译工具，采用 local-first 工作流：自动执行检测、OCR、图像修补（inpainting）与 LLM 翻译流水线，视觉模型和语言模型默认在本地运行以保护数据隐私。支持读取 PNG/JPEG/WebP/AVIF/JPEG XL、压缩包与 PDF，提供 Photoshop 风格的 GPU 画布工具用于清理与文字排版，可导出多层 PSD 等格式。翻译模型可选本地 GGUF 或托管/自托管 provider（BYOK）。提供 Windows/macOS/Linux 安装包，亦可从源码构建。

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

- 检测、OCR、修补、翻译四步流水线，可按页或按项目选择性执行
- 本地 GGUF 推理与托管 provider（BYOK）及订阅登录（ChatGPT/GitHub Copilot/Grok）
- 支持 CUDA、ROCm/HIP、Metal、Vulkan GPU 加速
- MCP server 支持 agent 驱动工作流

## 适用场景

- 本地翻译日文/中文漫画并保留图层导出
- 用画布工具清理原文并手工排版译文
- 通过 MCP 让 AI agent 自动处理翻译项目

## 场景标签

`图像视频处理` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L13: Koharu introduces a local-first workflow for manga translation, utilizing the power of ML to automate the process. 
> L16: > Koharu runs its vision models and LLMs **locally** on your machine to keep your data private and secure.
> L29: - Local GGUF inference and hosted providers for LLM translation, including ChatGPT, GitHub Copilot, and Grok sign-i

## 星数曲线

```mermaid
xychart-beta
    title "koharu-rs/koharu 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6778 --> 7187
    line [6812, 6830, 6850, 6862, 6872, 6884, 6894, 6899, 6912, 6922, 6929, 6946, 6957, 6970, 6985, 6993, 7005, 7025, 7037, 7043, 7054, 7074, 7104, 7114, 7131, 7141, 7153]
```

2026-11-25 6,812 → 2026-12-24 7,153（+341）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0ca3211f6708` · [字段定义](../../DATASET.md)*
