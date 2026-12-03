# checkpoint65/buzz-whisper-local-ai

⭐ 197 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/checkpoint65/buzz-whisper-local-ai) · 个人维护 · 中文 README

**Windows x64 免配置本地 AI 运行环境：开箱即用免编译**

面向 Windows 10/11 x64 用户的预配置自包含本地 AI 分发版，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，免除全局 Python 环境冲突与 C++ wheel 编译。提供一键启动的本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，内置便携式模型/LoRA 目录管理 checkpoints、LoRA 与 workflow JSON。安装途径为发布页的 setup 命令或离线 .zip 解压，最低要求 4 GB 内存与 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预捆绑 CUDA 12.8 与 Triton 的免依赖 Windows x64 环境
- GGUF/FP8 低显存量化，覆盖 8–24 GB NVIDIA RTX 显卡
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式目录统一管理 checkpoints、LoRA 与 workflow JSON

## 适用场景

- 在 Windows 上免编译直接运行本地 AI 推理
- 低显存显卡上通过 GGUF/FP8 量化运行模型
- 本地 WebUI 与 OpenAI 兼容 API 一起对外提供推理服务

## 场景标签

`图像生成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L13: **Buzz Whisper** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, 
> L21: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "checkpoint65/buzz-whisper-local-ai 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 196 --> 207
    line [206, 197]
```

2026-12-02 206 → 2026-12-03 197（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `8c4b8d337298` · [字段定义](../../DATASET.md)*
