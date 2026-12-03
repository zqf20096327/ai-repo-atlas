# semver509/esrgan-x4-fp8

⭐ 170 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/semver509/esrgan-x4-fp8) · 个人维护 · 中文 README

**Windows x64 本地 ESRGAN x4 超分便携整合包：解压即用**

面向 Windows 10/11 x64 用户的 ESRGAN x4 超分辨率工具预配置发行版，内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，免全局 Python 环境冲突与手动编译。启动本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，便携目录统一管理模型、LoRA 与工作流 JSON。提供 8–24GB 显存的低显存量化卸载。安装方式为门户下载 setup 命令或离线 .zip 解压。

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

- 自包含 Windows x64 便携包，免全局 Python 环境与 C++ 编译
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- GGUF/FP8 低显存量化，支持 8GB–24GB NVIDIA RTX GPU
- 便携目录管理 checkpoints、LoRA 与工作流 JSON

## 适用场景

- 在 Windows 本地对图片做 4 倍超分辨率放大
- 低显存 GPU 环境下运行量化后的超分模型
- 通过本地 API 端点把超分能力接入其他应用

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: **ESRGAN x4** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Tri
> L18: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L33: |**OS**|Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit|

## 星数曲线

```mermaid
xychart-beta
    title "semver509/esrgan-x4-fp8 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 169 --> 177
    line [176, 170]
```

2026-12-02 176 → 2026-12-03 170（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `2efbc21dab48` · [字段定义](../../DATASET.md)*
