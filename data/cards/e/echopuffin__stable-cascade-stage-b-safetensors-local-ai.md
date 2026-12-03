# echopuffin/stable-cascade-stage-b-safetensors-local-ai

⭐ 183 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/echopuffin/stable-cascade-stage-b-safetensors-local-ai) · 个人维护 · 中文 README

**预配置的 Stable Cascade Stage B Windows 便携版生成环境**

一个自包含的 Windows 10/11 x64 便携发行包，内置 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，用于本地运行 stable cascade stage b.safetensors 模型，免去全局 Python 环境配置与手动编译。提供一键启动的本地浏览器界面（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型、LoRA 与 workflow JSON 集中在便携目录中管理。安装方式为下载 portal 页的安装命令或离线 zip 解压。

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

- 内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，解压即用
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 针对 8GB/12GB/16GB/24GB NVIDIA RTX 显存的低显存量化卸载
- checkpoints、LoRAs、workflow JSON 集中于单一便携目录

## 适用场景

- 在 Windows 本地运行 Stable Cascade Stage B 生成图像
- 低显存显卡上通过 GGUF/FP8 量化运行模型
- 通过本地 API 端点接入自己的工作流

## 场景标签

`图像生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L13: **stable cascade stage b.safetensors** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bu
> L18: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L33: |**OS**|Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit|

## 星数曲线

```mermaid
xychart-beta
    title "echopuffin/stable-cascade-stage-b-safetensors-local-ai 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 182 --> 193
    line [192, 183]
```

2026-12-02 192 → 2026-12-03 183（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `694a5c7b9a5a` · [字段定义](../../DATASET.md)*
