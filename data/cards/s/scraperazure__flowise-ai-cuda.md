# scraperazure/flowise-ai-cuda

⭐ 166 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/scraperazure/flowise-ai-cuda) · 个人维护 · 中文 README

**Windows CUDA 便携版 AI Studio 发行包，开箱即用**

面向 Windows 10/11 x64 的预配置独立发行包，捆绑 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，声称无需全局 Python 环境或手动编译 C++ wheel 即可启动，同时提供本地 WebUI 与 OpenAI 兼容 API 端点，并以便携目录组织 checkpoints、LoRA 与工作流 JSON。安装方式为从 Release 页获取安装命令或下载 .zip 离线压缩包解压运行。README 标注版本 v2.6.7，最低内存 4 GB（建议 8 GB+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 的便携 Windows 发行包
- GGUF/FP8 低显存量化，适配 8–24GB NVIDIA RTX 显卡
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 提供 .zip 离线压缩包安装方式

## 适用场景

- 在 Windows 上无需配置 Python 环境直接运行
- 在 NVIDIA RTX 显卡上以量化方式运行模型
- 用便携目录统一管理 checkpoints、LoRA 与工作流

## 场景标签

`工作流自动化` `图像生成` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Flowise AI — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**
> L13: **Flowise AI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Tr
> L18: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "scraperazure/flowise-ai-cuda 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 165 --> 172
    line [171, 166]
```

2026-12-02 171 → 2026-12-03 166（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `cdbc7556433c` · [字段定义](../../DATASET.md)*
