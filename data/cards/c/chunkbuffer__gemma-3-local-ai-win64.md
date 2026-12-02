# chunkbuffer/gemma-3-local-ai-win64

⭐ 619 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/chunkbuffer/gemma-3-local-ai-win64) · 个人维护

**给 Windows x64 用户提供免配置的 Gemma 3 本地运行整合包**

面向 Windows 10/11 x64 的 Gemma 3 预配置整合发行版，捆绑 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，声称无需全局 Python 环境或手动编译 C++ wheel 即可直接启动。提供一键启动的本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，附带便携式模型/LoRA 目录结构。安装方式为 portal 页面给出的 setup 命令或下载 .zip 离线压缩包解压。针对 8GB–24GB 显存的 NVIDIA RTX GPU 提供低显存量化方案。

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

- 捆绑 CUDA 12.8、Triton 与 GGUF/FP8 量化运行时的 Windows x64 整合包
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 针对 8GB–24GB NVIDIA RTX GPU 的低显存量化与显存卸载
- 便携式模型与 LoRA 目录结构

## 适用场景

- 在 Windows 本地无 Python 环境冲突地运行 Gemma 3
- 通过浏览器界面与本地模型交互
- 通过 OpenAI 兼容 API 在本机接入模型服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **Gemma 3** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Trito
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L35: |**Memory**|4 GB RAM minimum (8 GB+ recommended)|


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `2bfc5af8a043` · [字段定义](../../DATASET.md)*
