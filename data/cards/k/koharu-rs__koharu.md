# koharu-rs/koharu

⭐ 6,993 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/koharu-rs/koharu) · [官网](https://koharu.rs) · 个人维护

**本地运行的 Rust 漫画翻译工具：检测、OCR、修复与 LLM 翻译**

Koharu 提供本地优先的漫画翻译工作流，串联对象检测、OCR、图像修复与 LLM 翻译四类模型，视觉模型与语言模型均在本地运行以保持数据隐私。支持面板/气泡/文字/拟声词的检测分割，日中韩英 OCR，生成式修复去除原文，多语言排版（竖排 CJK、RTL、字体回退），并可导出 PNG、CBZ、PDF 与分层 PSD。翻译可走本地 GGUF 模型或带 API key 的云端 provider，另提供 MCP server 供 AI agent 调用。发布版覆盖 Windows、macOS 与 Linux。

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

- 检测、OCR、修复、翻译四阶段流水线可按页或按项目选择性执行
- 支持 CUDA、ROCm/HIP、Metal、Vulkan 四种硬件加速路径
- 本地 GGUF 推理与多家云端 provider（BYOK）及订阅登录接入
- MCP server 支持 agent 驱动的翻译工作流

## 适用场景

- 把日文漫画批量翻译成中英文并导出 CBZ/PDF
- 汉化组对 OCR 与翻译结果做人工校对和分层 PSD 后期
- 离线环境下用本地模型翻译漫画保护数据隐私

## 场景标签

`图像视频处理` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L13: Koharu introduces a local-first workflow for manga translation, utilizing the power of ML to automate the process. 
> L16: > Koharu runs its vision models and LLMs **locally** on your machine to keep your data private and secure.
> L29: - Local GGUF inference and hosted providers for LLM translation, including ChatGPT, GitHub Copilot, and Grok sign-i

## 星数曲线

```mermaid
xychart-beta
    title "koharu-rs/koharu 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 6626 --> 7017
    line [6658, 6667, 6674, 6685, 6694, 6720, 6750, 6755, 6779, 6798, 6812, 6830, 6850, 6862, 6872, 6884, 6894, 6899, 6912, 6922, 6929, 6946, 6957, 6970, 6985]
```

2026-11-13 6,658 → 2026-12-12 6,985（+327）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `42d11a54ce6f` · [字段定义](../../DATASET.md)*
