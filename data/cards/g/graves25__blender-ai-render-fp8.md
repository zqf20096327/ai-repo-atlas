# graves25/blender-ai-render-fp8

⭐ 164 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/graves25/blender-ai-render-fp8) · 个人维护 · 中文 README

**面向 Windows 用户的 Blender AI 渲染便携整合包**

v3.9.7 是一个自包含的 Windows 10/11 x64 便携发行版，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，宣称无需全局 Python 环境或手动编译即可直接启动。功能包括便携式模型/LoRA 目录管理、一键启动本地浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点、面向 8-24GB NVIDIA RTX 显存的低显存量化加载。安装方式为 Release 页面提供的安装命令或下载 .zip 离线压缩包解压，配置存于 config/settings.json。README 未说明具体生成的媒体类型。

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

- 自包含便携包：捆绑 CUDA 12.8、Triton、FlashAttention-2，免 Python 环境冲突与 C++ 编译
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- GGUF/FP8 低显存量化，支持 8/12/16/24GB NVIDIA RTX 显卡
- 便携式 checkpoints、LoRA、workflow JSON 目录管理

## 适用场景

- 在 Windows 10/11 本地启动 AI 渲染 WebUI 工作室
- 通过 OpenAI 兼容 API 端点在本地调用生成服务
- 在 8-24GB 显存的 RTX 显卡上以 FP8/GGUF 量化方式加载模型

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L13: **Blender AI Render** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 1
> L19: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L29: |**OS**|Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit|

## 星数曲线

```mermaid
xychart-beta
    title "graves25/blender-ai-render-fp8 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 163 --> 168
    line [167, 164]
```

2026-12-02 167 → 2026-12-03 164（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `5bc4ac8b0c0a` · [字段定义](../../DATASET.md)*
