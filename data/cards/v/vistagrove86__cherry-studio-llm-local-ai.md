# vistagrove86/cherry-studio-llm-local-ai

⭐ 193 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/vistagrove86/cherry-studio-llm-local-ai) · 个人维护 · 中文 README

**面向 Windows 用户的本地 LLM 便携发行包：免编译直接运行**

一个预先配置的自包含 Windows 10/11 x64 分发包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，宣称无需全局 Python 环境或手动编译即可启动。提供本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，以便携目录管理模型检查点、LoRA 与工作流 JSON。安装方式为从 Release 页面获取包引导命令或离线 zip 归档，参数经 settings/runtime.json 调整。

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

- 捆绑 CUDA 12.8 与 Triton 的免编译运行环境
- 本地 WebUI 与 OpenAI 兼容 API 端点一键启动
- GGUF/FP8 低显存量化，面向 8–24GB NVIDIA RTX GPU
- 便携目录统一存放模型、LoRA 与工作流 JSON

## 适用场景

- 在 Windows 上免配置运行本地 LLM 推理服务
- 低显存 GPU 上通过量化方案运行模型
- 以便携方式携带模型与工作流目录

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: **Cherry Studio LLM** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 1
> L15: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `f4f0a9ace816` · [字段定义](../../DATASET.md)*
