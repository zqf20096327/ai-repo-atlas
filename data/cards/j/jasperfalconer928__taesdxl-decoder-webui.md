# jasperfalconer928/taesdxl-decoder-webui

⭐ 202 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/jasperfalconer928/taesdxl-decoder-webui) · 个人维护

**Windows 便携整合包：本地运行 TaesdXL 图像生成与 API 服务**

面向 Windows 10/11 x64 用户的预配置图像生成整合包，自带 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，解压后可直接启动本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，无需配置全局 Python 环境或手动编译 C++ wheel。提供便携式模型与 LoRA 目录管理，宣称适配 8GB 至 24GB 显存的 NVIDIA RTX GPU；最低内存 4GB（建议 8GB+），依赖 Visual C++ Redistributable（已捆绑）。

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

- 预捆绑 CUDA 12.8 与 Triton 的免安装便携环境
- GGUF 与 FP8 低显存量化，面向 8GB-24GB NVIDIA RTX GPU
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式 checkpoints/LoRA/工作流 JSON 目录组织

## 适用场景

- 在 Windows 上免环境配置运行 TaesdXL 图像生成
- 低显存显卡上通过量化运行图像生成
- 通过本地 OpenAI 兼容 API 接入图像生成能力

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **TAESDXL Decoder — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**
> L13: **TAESDXL Decoder** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.
> L21: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "jasperfalconer928/taesdxl-decoder-webui 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 201 --> 210
    line [209, 202]
```

2026-12-02 209 → 2026-12-03 202（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `8267f7cf0b7e` · [字段定义](../../DATASET.md)*
