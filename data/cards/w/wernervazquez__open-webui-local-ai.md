# wernervazquez/open-webui-local-ai

⭐ 180 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/wernervazquez/open-webui-local-ai) · 个人维护

**Open WebUI 的 Windows x64 便携分发包：免编译本地运行 AI WebUI**

自称是 Open WebUI（v2.1.8）的预配置、自包含 Windows 10/11 x64 分发，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，宣称无需全局 Python 环境或手动编译 C++ wheel 即可直接启动。启动后同时提供浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型/LoRA/工作流存放在单一便携目录。安装方式为发布页下载 zip 解压或执行安装命令；面向希望在 Windows 本地运行该 WebUI 的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捆绑 CUDA 12.8 与 Triton 的 Windows x64 即开环境
- GGUF/FP8 低显存量化，适配 8–24GB NVIDIA RTX GPU
- 一键启动 WebUI 与 OpenAI 兼容 API 端点
- 便携式模型/LoRA/工作流目录

## 适用场景

- 在 Windows 上免环境配置地本地运行 Open WebUI
- 在低显存 RTX GPU 上以量化方式运行模型
- 需要本地 OpenAI 兼容 API 端点接入工具

## 场景标签

 · 领域:本地 AI 推理工具

## 证据(README 行号)

> L13: **Open WebUI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Tr
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `04bd2bdff9a4` · [字段定义](../../DATASET.md)*
