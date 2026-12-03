# closure5573/facefusion-fp8

⭐ 316 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/closure5573/facefusion-fp8) · 个人维护

**面向 Windows 用户的 FaceFusion 免安装预配置发行包**

FaceFusion v3.1.8 的 Windows 10/11 x64 独立发行版，预打包 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，免全局 Python 环境与手动编译即可启动。提供本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，内置便携式模型与 LoRA 目录。安装方式为门户页面给出的安装命令或下载 zip 解压运行。要求 NVIDIA RTX GPU，最低 4GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预打包 CUDA 12.8/Triton/FlashAttention-2 的免编译 Windows x64 环境
- GGUF 与 FP8 低显存量化，针对 8-24GB NVIDIA RTX GPU
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式模型、LoRA 与工作流 JSON 目录

## 适用场景

- 在 Windows 上免配置环境直接运行 FaceFusion
- 低显存 RTX 显卡上以 GGUF/FP8 量化运行
- 通过本地 API 端点对接其他工具

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: **FaceFusion** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Tr
> L21: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "closure5573/facefusion-fp8 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 315 --> 327
    line [326, 316]
```

2026-12-02 326 → 2026-12-03 316（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `ad357041474a` · [字段定义](../../DATASET.md)*
