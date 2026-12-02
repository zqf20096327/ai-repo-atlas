# washer46/deepseek-r1-local-fp8-x64

⭐ 148 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/washer46/deepseek-r1-local-fp8-x64) · 个人维护

**面向 Windows x64 的 DeepSeek R1 本地运行便携包与 WebUI**

一个预配置、自包含的 Windows 10/11 x64 发行包，捆绑 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，宣称无需全局 Python 环境或手动 C++ 编译即可启动。提供本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，内置便携模型与 LoRA 目录。面向希望本地运行 DeepSeek R1 的 NVIDIA RTX GPU 用户。安装方式为 Release 页下载 zip 解压或执行安装命令。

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

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 的自包含 Windows x64 包
- GGUF/FP8 量化，支持 8GB–24GB VRAM 的内存卸载
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携模型/LoRA/工作流目录，配置存于 settings.json

## 适用场景

- 在本地 NVIDIA GPU 上离线运行 DeepSeek R1
- 通过浏览器 WebUI 进行对话生成
- 通过 OpenAI 兼容端点接入本地 API

## 场景标签

`推理引擎` `模型量化` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L13: **DeepSeek R1 Local Studio Local Ollama GUI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribu
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `d560d2440c95` · [字段定义](../../DATASET.md)*
