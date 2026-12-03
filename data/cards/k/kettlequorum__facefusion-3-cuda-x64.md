# kettlequorum/facefusion-3-cuda-x64

⭐ 250 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/kettlequorum/facefusion-3-cuda-x64) · 个人维护

**FaceFusion 3 的 Windows x64 CUDA/FP8 便携整合包**

将 FaceFusion 3（v3.7.2）打包为 Windows 10/11 x64 的自包含分发版，内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，启动时无需配置全局 Python 环境或手动编译 C++ wheel。提供一键启动的本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型与 LoRA 以便携目录组织。面向 8GB–24GB 显存的 NVIDIA RTX GPU 用户。安装途径为发布页下载或离线 zip 解压。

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

- 内置 CUDA 12.8 与 Triton 的免配置运行环境
- GGUF/FP8 低显存量化，支持 8GB–24GB RTX GPU
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 模型、LoRA 与工作流 JSON 的便携式目录组织

## 适用场景

- 在 Windows 上免编译直接运行 FaceFusion 3
- 低显存 GPU 环境下以量化方式运行人像处理模型
- 本地 WebUI 与 API 服务方式调用人像处理功能

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **FaceFusion 3** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, 
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "kettlequorum/facefusion-3-cuda-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 249 --> 263
    line [262, 250]
```

2026-12-02 262 → 2026-12-03 250（-12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `fa921601ee9f` · [字段定义](../../DATASET.md)*
