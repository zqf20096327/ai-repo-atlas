# rustacean184/taesd-decoder-cuda

⭐ 272 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/rustacean184/taesd-decoder-cuda) · 个人维护

**给 Windows 用户提供的 TAESD 解码器 CUDA 免安装整合包**

面向 Windows 10/11 x64 的 TAESD Decoder 预配置整合发行包，内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，免全局 Python 环境冲突、免手动编译 C++ wheel。提供便携式模型与 LoRA 目录、一键启动本地 WebUI（127.0.0.1:7860）及 OpenAI 兼容 API 端点，针对 8GB–24GB 显存的 NVIDIA RTX GPU 做低显存量化。通过 Release 页面下载 .zip 解压运行，配置存于 config/settings.json。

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

- 内置 CUDA 12.8、Triton 与 FlashAttention-2 运行时，免 Python 环境冲突与手动编译
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- GGUF/FP8 量化与显存卸载，覆盖 8GB–24GB NVIDIA RTX GPU
- 便携式目录统一管理 checkpoints、LoRA 与工作流 JSON

## 适用场景

- 在 Windows 上免编译运行 TAESD 解码器
- 低显存 NVIDIA GPU 上做量化解码推理
- 通过本地 API 端点接入现有工作流

## 场景标签

`图像生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L13: **TAESD Decoder** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8,
> L19: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L21: - **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.

## 星数曲线

```mermaid
xychart-beta
    title "rustacean184/taesd-decoder-cuda 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 271 --> 282
    line [281, 272]
```

2026-12-02 281 → 2026-12-03 272（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `73bbb43d76eb` · [字段定义](../../DATASET.md)*
