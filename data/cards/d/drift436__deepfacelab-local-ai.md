# drift436/deepfacelab-local-ai

⭐ 184 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/drift436/deepfacelab-local-ai) · 个人维护 · 中文 README

**Windows x64 免编译便携版 DeepFaceLab 本地分发包**

README 声明这是一个预配置、自包含的 Windows 10/11 x64 分发包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，免全局 Python 环境冲突与手动 C++ wheel 编译，直接启动。提供一键本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型/LoRA/工作流集中于便携目录。安装方式为发布页的一行命令引导或离线 zip 压缩包，参数经 config/app.json 调整。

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

- 捆绑 CUDA 12.8 与 Triton 的免编译便携环境
- GGUF 与 FP8 低显存量化，适配 8-24GB NVIDIA RTX 显卡
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- FlashAttention-2 与 SageAttention 加速内核

## 适用场景

- 在 Windows 本地 GPU 上运行 DeepFaceLab 无需配置 Python 环境
- 通过浏览器界面操作便携版工作区
- 在低显存 RTX 显卡上以量化方式运行

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L11: **DeepFaceLab** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, T
> L16: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `3467a169cd0b` · [字段定义](../../DATASET.md)*
