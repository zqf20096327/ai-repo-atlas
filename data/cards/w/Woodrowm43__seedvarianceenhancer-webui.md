# Woodrowm43/seedvarianceenhancer-webui

⭐ 69 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Woodrowm43/seedvarianceenhancer-webui) · [官网](https://ayamgroupe.com/workspace.php?kit=seedvarianceenhancer-webui) · 个人维护 · 中文 README

**Windows 便携版 Stable Diffusion 图像生成 WebUI 整合包**

SeedVarianceEnhancer 是一个面向 Windows 10/11 x64 的预配置便携分发包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，免全局 Python 环境冲突与手动编译。提供浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，内置便携模型与 LoRA 目录管理。针对 8–24GB 显存的 NVIDIA RTX GPU 提供低显存量化卸载。安装方式为下载门户命令或离线 .zip 解压。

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

- 预捆绑 CUDA 12.8、Triton、FlashAttention-2，免环境冲突
- GGUF/FP8 量化支持 8–24GB NVIDIA RTX GPU 低显存运行
- 同时提供本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式模型/LoRA/工作流 JSON 目录组织

## 适用场景

- 在 Windows 上免配置运行图像生成模型
- 低显存显卡上以量化方式生成图像
- 通过 OpenAI 兼容 API 端点调用本地生成服务

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **SeedVarianceEnhancer** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUD
> L19: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L20: - **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.

## 星数曲线

```mermaid
xychart-beta
    title "Woodrowm43/seedvarianceenhancer-webui 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 57 --> 208
    line [196, 192, 69]
```

2026-12-02 196 → 2026-12-04 69（-127）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 low · 依据 README sha `2c235b4158ab` · [字段定义](../../DATASET.md)*
