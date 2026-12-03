# catherinehosseini/trellis-3d-cuda

⭐ 416 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/catherinehosseini/trellis-3d-cuda) · 个人维护 · 中文 README

**面向 Windows 用户的 TRELLIS 3D 预配置 CUDA 便携发行包**

提供 Windows 10/11 x64 的 TRELLIS 3D 预打包发行版，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，声称免去全局 Python 环境与手动编译 C++ wheel。启动本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点；内置便携式模型/LoRA/工作流目录与低显存卸载配置，覆盖 8GB–24GB NVIDIA RTX GPU。通过门户安装命令或离线 .zip 包获取，以 config/settings.json 配置启动。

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

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 的免编译 Windows x64 环境
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- GGUF/FP8 量化与低显存卸载（8/12/16/24GB RTX）
- 便携式模型、LoRA 与工作流 JSON 目录

## 适用场景

- 在 Windows 上免配置环境直接运行 TRELLIS 3D
- 低显存 RTX 显卡本地生成 3D 内容
- 通过 OpenAI 兼容 API 在本机接入 3D 生成

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **TRELLIS 3D** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Tr
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "catherinehosseini/trellis-3d-cuda 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 415 --> 429
    line [428, 416]
```

2026-12-02 428 → 2026-12-03 416（-12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 low · 依据 README sha `0b6d6daf2416` · [字段定义](../../DATASET.md)*
