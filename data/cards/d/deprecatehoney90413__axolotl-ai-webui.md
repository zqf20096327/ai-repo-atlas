# deprecatehoney90413/axolotl-ai-webui

⭐ 153 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/deprecatehoney90413/axolotl-ai-webui) · 个人维护

**预配置的 Windows x64 AI 运行时便携包：解压即启 WebUI 与 API**

一个面向 Windows 10/11 x64 的自包含分发包，内置 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，宣称无需全局 Python 环境或手动编译 C++ wheel 即可启动。提供一键启动的浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型检查点、LoRA 与工作流 JSON 存放于便携目录。安装途径为发布页的一行命令引导器或离线 zip 包，参数通过 config/app.json 调整。README 未说明具体支持哪些模型或任务类型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 CUDA 12.8 与 Triton 的免编译 Windows x64 运行环境
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- GGUF/FP8 量化支持 8GB–24GB NVIDIA RTX 显存的低显存卸载
- 便携式模型与 LoRA 目录管理

## 适用场景

- 在 Windows 上跳过环境配置直接运行本地 AI 推理服务
- 通过 OpenAI 兼容 API 在本地接入自己的应用
- 低显存 RTX 显卡上运行量化模型

## 场景标签

 · 领域:LLM 推理基础设施/分发打包

## 证据(README 行号)

> L11: **Axolotl AI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Tr
> L16: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 low · 依据 README sha `9be94c998686` · [字段定义](../../DATASET.md)*
