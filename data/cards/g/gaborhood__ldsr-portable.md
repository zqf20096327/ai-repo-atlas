# gaborhood/ldsr-portable

⭐ 3 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/gaborhood/ldsr-portable) · 个人维护 · 中文 README

**Windows x64 本地 CUDA/GGUF 推理运行器与便携 WebUI 工作区**

一个预配置、自包含的 Windows 10/11 (x64) 发行包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，启动时无需全局 Python 环境或手动编译 C++ wheel。提供便携式模型与 LoRA 目录管理、一键启动本地 WebUI（127.0.0.1:7860）及 OpenAI 兼容 API 端点，并针对 8–24GB NVIDIA RTX GPU 做低显存量化卸载。安装方式为在线安装命令或下载离线 zip 解压运行。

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

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 的免编译便携环境
- 一键启动浏览器 WebUI 与 OpenAI 兼容 API 端点
- GGUF/FP8 低显存量化，覆盖 8/12/16/24GB RTX GPU
- 便携式 checkpoints/LoRA/workflow 目录组织

## 适用场景

- 在 Windows 本地运行图像生成与 LLM 推理工作流
- 避免配置全局 Python 环境和编译依赖
- 低显存 GPU 上通过量化运行模型

## 场景标签

`图像生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L13: **LDSR** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, 
> L18: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "gaborhood/ldsr-portable 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 236
    line [215, 214, 78, 11, 3, 3]
```

2026-12-02 215 → 2026-12-08 3（-212）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `d5e8c34fb919` · [字段定义](../../DATASET.md)*
