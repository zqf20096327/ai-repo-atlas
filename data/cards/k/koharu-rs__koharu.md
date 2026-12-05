# koharu-rs/koharu

⭐ 6,922 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/koharu-rs/koharu) · [官网](https://koharu.rs) · 个人维护

**Rust 编写的本地漫画翻译工具：检测、OCR、修补与翻译一条龙**

面向漫画汉化/翻译流程的本地优先桌面应用：将版面检测、OCR、生成式修补与 LLM 翻译串成可选执行的流水线，支持页级或项目级分步处理。视觉模型与 LLM 默认在本机运行以保持数据私密，翻译也可接云端 API 或订阅登录。支持栅格图、压缩包与 PDF 的项目管理，GPU 画布用于手动清理与文字排版，可导出 PNG/CBZ/PDF/分层 PSD。通过 release 安装包、WinGet 或 Homebrew 获取，支持 CUDA、ROCm/HIP、Metal、Vulkan 加速。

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

- 检测/OCR/翻译/修补可分步选择性执行（页级或项目级）
- OCR 覆盖日、中、韩、英四种漫画文本
- 本地 GGUF 推理与多家云端/自托管 LLM 提供方（BYOK）
- 导出 PNG、CBZ、PDF 与分层 PSD，含竖排 CJK 与 RTL 排版

## 适用场景

- 把日文漫画批量翻译成中文并保留原版式导出
- 手动修补生成文字区域的底图并自行排版译文
- 本地运行模型处理不愿上传云端的扫描件

## 场景标签

`图像视频处理` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L13: Koharu introduces a local-first workflow for manga translation, utilizing the power of ML to automate the process. 
> L29: - Local GGUF inference and hosted providers for LLM translation, including ChatGPT, GitHub Copilot, and Grok sign-i

## 星数曲线

```mermaid
xychart-beta
    title "koharu-rs/koharu 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 6433 --> 6966
    line [6565, 6477, 6617, 6631, 6642, 6653, 6658, 6667, 6674, 6685, 6694, 6720, 6750, 6755, 6779, 6798, 6812, 6830, 6850, 6862, 6872, 6884, 6894, 6899, 6912, 6922]
```

2026-11-02 6,565 → 2026-12-05 6,922（+357）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1f1c4b1f3a26` · [字段定义](../../DATASET.md)*
