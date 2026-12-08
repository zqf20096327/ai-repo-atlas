# koharu-rs/koharu

⭐ 6,957 · Rust · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/koharu-rs/koharu) · [官网](https://koharu.rs) · 个人维护 · 中文 README

**给漫画读者/汉化者的本地 ML 漫画翻译桌面工具**

用 Rust 编写的本地优先漫画翻译工具，串联目标检测、OCR、图像修复与 LLM 翻译四类模型完成流程自动化。支持光栅图/压缩包/PDF 项目管理、页面或项目级选择性流水线、日中韩英 OCR、生成式修复去除原文、校对界面、GPU 画布手动排版（自动适配、字体回退、竖排 CJK、RTL），可导出 PNG/CBZ/PDF/分层 PSD。视觉模型与 LLM 默认在本机运行以保护数据；翻译可切换本地 GGUF 模型或云端 API。提供 Windows/macOS/Linux 发行包，另含面向 AI agent 的 MCP 服务器。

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

- 检测、OCR、翻译、修复流水线按页/项目选择性执行
- 视觉模型与 LLM 本地运行，数据不出本机
- 支持 CUDA、ROCm/HIP、Metal、Vulkan 四种硬件加速
- 内置 MCP 服务器，可被 AI agent 驱动

## 适用场景

- 本地自动翻译日文漫画并保留分层导出
- 汉化组做检测/OCR/修复后的校对与排版
- 通过本地 LLM 离线翻译而不上传图像

## 场景标签

`图像视频处理` `目标检测` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L13: Koharu introduces a local-first workflow for manga translation, utilizing the power of ML to automate the process. 
> L16: > Koharu runs its vision models and LLMs **locally** on your machine to keep your data private and secure.
> L26: - Selective pipeline for detection, OCR, translation, and inpainting at page or project scope

## 星数曲线

```mermaid
xychart-beta
    title "koharu-rs/koharu 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 6585 --> 6978
    line [6617, 6631, 6642, 6653, 6658, 6667, 6674, 6685, 6694, 6720, 6750, 6755, 6779, 6798, 6812, 6830, 6850, 6862, 6872, 6884, 6894, 6899, 6912, 6922, 6929, 6946, 6946]
```

2026-11-08 6,617 → 2026-12-08 6,946（+329）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `801c7681ac11` · [字段定义](../../DATASET.md)*
