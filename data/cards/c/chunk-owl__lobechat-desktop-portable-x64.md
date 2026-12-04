# chunk-owl/lobechat-desktop-portable-x64

⭐ 79 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/chunk-owl/lobechat-desktop-portable-x64) · [官网](https://lexantix.ro/release-node.php?ref=lobechat-desktop-portable-x64) · 个人维护

**LobeChat 桌面版的 Windows x64 便携分发包**

提供 LobeChat Desktop v1.6.3 的 Windows 10/11（x64）独立便携发行包，README 声明内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，可直接启动，无需配置全局 Python 环境或手动编译 C++ wheel。安装方式为从发布页下载 .zip 压缩包解压，或使用发布页提供的安装命令；配置位于 config/settings.json。系统要求 Windows 10 22H2 / Windows 11、4GB 内存（推荐 8GB+），VC++ 运行库随包附带。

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

- 预打包 CUDA 12.8 与 Triton 的免配置运行环境
- 支持 GGUF/FP8 低显存量化与显存卸载
- 本地启动 WebUI（127.0.0.1:7860）及 OpenAI 兼容 API 端点
- 便携式模型与 LoRA 目录组织 checkpoints、LoRA 与 workflow JSON

## 适用场景

- 在 Windows 上免环境配置运行 LobeChat 桌面版
- 在 NVIDIA RTX 显卡上以量化方式本地运行
- 通过本地 OpenAI 兼容 API 端点接入其他工具

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L13: **LobeChat Desktop** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 low · 依据 README sha `2f5d3735e098` · [字段定义](../../DATASET.md)*
