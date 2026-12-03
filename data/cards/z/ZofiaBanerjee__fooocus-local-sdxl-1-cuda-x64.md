# ZofiaBanerjee/fooocus-local-sdxl-1-cuda-x64

⭐ 185 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/ZofiaBanerjee/fooocus-local-sdxl-1-cuda-x64) · 个人维护

**Fooocus SDXL 一键 Windows 便携整合包，本地生成图像**

面向 Windows 10/11 x64 的 Fooocus 预配置便携发行版，捆绑 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，免全局 Python 环境与手动 C++ 编译。启动本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，提供 checkpoint/LoRA/workflow 的便携目录组织。支持 8–24GB NVIDIA RTX 显存的低显存量化卸载，最低 4GB RAM。通过 Release 页面下载 zip 解压运行。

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

- 预捆绑 CUDA 12.8/Triton/FlashAttention-2 的一键运行环境
- GGUF 与 FP8 低显存量化（8–24GB NVIDIA RTX）
- 同时启动浏览器 WebUI 与 OpenAI 兼容 API 端点
- 便携式模型与 LoRA 目录管理

## 适用场景

- 在 Windows 本地一键运行 Fooocus 生成 SDXL 图像
- 低显存显卡上通过 FP8/GGUF 量化运行生图模型
- 本地 API 端点供其他程序调用图像生成

## 场景标签

`图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L13: **Fooocus Local Studio SDXL 1-Click Portable** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distrib
> L18: - **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "ZofiaBanerjee/fooocus-local-sdxl-1-cuda-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 184 --> 189
    line [188, 185]
```

2026-12-02 188 → 2026-12-03 185（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `e523e289a688` · [字段定义](../../DATASET.md)*
