# thatcherrivet27/stable-cascade-stage-b-local-ai

⭐ 242 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/thatcherrivet27/stable-cascade-stage-b-local-ai) · 个人维护

**Windows 预配置的 Stable Cascade Stage B 本地便携运行包**

面向 Windows 10/11 x64 用户的预配置自包含发行包，捆绑 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，用于本地运行 Stable Cascade Stage B lite 模型；启动浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，内置便携的模型/LoRA/工作流目录。README 未给出源码构建方式，仅提供发布页下载与离线 zip 解压安装路径，并通过 config/settings.json 配置。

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

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 的自包含 Windows 发行包
- GGUF/FP8 低显存量化，面向 8GB–24GB NVIDIA RTX 显卡
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携目录统一管理 checkpoints、LoRA 与工作流 JSON

## 适用场景

- 在 Windows 上免编译运行 Stable Cascade 图像生成
- 8GB 显存显卡下用 FP8/GGUF 量化降低占用
- 通过本地 API 端点集成到现有工作流

## 场景标签

`图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L13: **Stable Cascade: stage b lite.safetensors** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribut
> L18: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L33: |**OS**|Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit|

## 星数曲线

```mermaid
xychart-beta
    title "thatcherrivet27/stable-cascade-stage-b-local-ai 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 241 --> 252
    line [251, 242]
```

2026-12-02 251 → 2026-12-03 242（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `3ea9f6f03212` · [字段定义](../../DATASET.md)*
