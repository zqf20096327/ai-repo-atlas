# Jeffereyn163/gpt2-webui

⭐ 204 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Jeffereyn163/gpt2-webui) · 个人维护

**Windows 便携版本地模型推理运行时发行包：免配置直接启动 WebUI 与 API**

面向 Windows 10/11 x64 的自包含发行包，预捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，宣称无需全局 Python 环境或手动编译即可启动。提供本地浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型检查点、LoRA 与 workflow JSON 集中在便携目录中。安装方式为发布页在线安装命令或下载 zip 离线解压；最低 4GB 内存，针对 8–24GB 显存的 NVIDIA RTX GPU 做显存卸载优化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预捆绑 CUDA 12.8、Triton 与 FlashAttention-2，免编译直接运行
- GGUF 与 FP8 低显存量化，支持 8/12/16/24GB NVIDIA RTX GPU
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式模型与 LoRA 目录结构

## 适用场景

- 在 Windows 上免环境配置地运行本地推理 Studio
- 低显存 GPU 上以 GGUF/FP8 量化方式加载模型
- 通过本地 OpenAI 兼容 API 供其他程序调用

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **gpt2** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, 
> L21: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "Jeffereyn163/gpt2-webui 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 203 --> 210
    line [209, 204]
```

2026-12-02 209 → 2026-12-03 204（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `3b0746d08580` · [字段定义](../../DATASET.md)*
