# rubeno70/taesd3-decoder-local-ai

⭐ 191 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/rubeno70/taesd3-decoder-local-ai) · 个人维护

**Windows x64 本地 AI 生图便携运行时整合包（TAESD3 Decoder）**

面向 Windows 10/11 x64 用户的预配置自包含发行版，捆绑 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，宣称免全局 Python 环境冲突、免手动 C++ wheel 编译。启动后提供本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，内置便携式 checkpoints/LoRA/workflow 目录。安装方式为在线 setup 命令或下载 .zip 离线压缩包解压运行。README 未展示具体源代码内容。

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

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 运行时的便携发行版
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- GGUF 与 FP8 低显存量化，面向 8-24GB NVIDIA RTX GPU
- 便携式模型与 LoRA 目录组织 checkpoints/LoRA/workflow JSON

## 适用场景

- 在 Windows 本地无需配置 Python 环境直接运行图像生成工作流
- 通过 127.0.0.1:7860 的浏览器界面进行本地生成
- 在低显存 NVIDIA GPU 上使用量化模型运行

## 场景标签

`图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L13: **TAESD3 Decoder** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8
> L19: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L21: - **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.

## 星数曲线

```mermaid
xychart-beta
    title "rubeno70/taesd3-decoder-local-ai 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 190 --> 201
    line [200, 191]
```

2026-12-02 200 → 2026-12-03 191（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `dad2b7315077` · [字段定义](../../DATASET.md)*
