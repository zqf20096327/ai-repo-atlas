# tesfayevillanueva39008/whisperkit-coreml-portable

⭐ 197 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/tesfayevillanueva39008/whisperkit-coreml-portable) · 个人维护

**Windows 免安装整合包：捆绑 CUDA/量化运行时的本地生成工作室**

面向 Windows 10/11 x64 的预配置独立发行版，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，声称无需全局 Python 环境或手动编译 C++ wheel 即可启动。提供便携式模型与 LoRA 目录管理，一键启动本地 WebUI（127.0.0.1:7860）及 OpenAI 兼容 API 端点。安装通过发布页下载安装命令或 .zip 离线包解压完成。注意：README 未说明具体承载哪个模型或生成任务，仓库标签堆砌大量关键词，可信度存疑。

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

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 的免编译运行环境
- GGUF/FP8 低显存量化，面向 8-24GB NVIDIA RTX 显卡
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式 checkpoints/LoRA/workflow 目录结构

## 适用场景

- 在 Windows 上免配置运行本地生成工作室
- 低显存显卡上使用 GGUF/FP8 量化推理
- 通过 OpenAI 兼容 API 在本地调用模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L13: **whisperkit-coreml** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 1
> L21: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "tesfayevillanueva39008/whisperkit-coreml-portable 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 196 --> 204
    line [203, 197]
```

2026-12-02 203 → 2026-12-03 197（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 low · 依据 README sha `a049d99a1203` · [字段定义](../../DATASET.md)*
