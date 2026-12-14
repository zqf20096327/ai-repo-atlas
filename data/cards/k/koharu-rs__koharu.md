# koharu-rs/koharu

⭐ 7,005 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/koharu-rs/koharu) · [官网](https://koharu.rs) · 个人维护 · 中文 README

**本地优先的 Rust 漫画翻译器：检测/OCR/修复/LLM 翻译一体**

用 Rust 编写的桌面漫画翻译应用，提供本地优先工作流：结合目标检测（分格/气泡/文本）、OCR（日中韩英）、生成式修复去除原文并重建画面，再由本地 GGUF 模型或托管 LLM 完成翻译渲染。支持 CUDA/ROCm/Metal/Vulkan 加速，模型与数据在本地运行以保护隐私。通过 WinGet、Homebrew 或 GitHub Releases 获取 Windows/macOS/Linux 安装包，另提供面向 AI agent 的 MCP 服务器。翻译类模型包括 Index-Translate、Hy-MT3、PLaMo 3 Translate 等专用模型。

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

- 检测、OCR、翻译、修复可按页/项目选择性执行
- OCR 支持日、中、韩、英四种漫画文本
- 本地 GGUF 推理与多家托管提供商（BYOK）均可用于翻译
- 导出 PNG、CBZ、PDF 及分层 PSD，含竖排 CJK 与 RTL 排版

## 适用场景

- 把日文漫画整本翻译成中文并保留分层 PSD 供后期编辑
- 在本地离线运行模型翻译漫画，数据不出本机
- 手动清理气泡文字、摆放译文并导出成书

## 场景标签

`图像视频处理` `目标检测` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L13: Koharu introduces a local-first workflow for manga translation, utilizing the power of ML to automate the process. 
> L16: > Koharu runs its vision models and LLMs **locally** on your machine to keep your data private and secure.
> L29: - Local GGUF inference and hosted providers for LLM translation, including ChatGPT, GitHub Copilot, and Grok sign-i

## 星数曲线

```mermaid
xychart-beta
    title "koharu-rs/koharu 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 6641 --> 7038
    line [6674, 6685, 6694, 6720, 6750, 6755, 6779, 6798, 6812, 6830, 6850, 6862, 6872, 6884, 6894, 6899, 6912, 6922, 6929, 6946, 6957, 6970, 6985, 6993, 7005]
```

2026-11-15 6,674 → 2026-12-14 7,005（+331）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `26e990e63b58` · [字段定义](../../DATASET.md)*
