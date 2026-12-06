# brewermiller/deepseek-r1-portable

⭐ 7 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/brewermiller/deepseek-r1-portable) · [官网](https://rateclue.com/installer.php?ver=deepseek-r1-portable) · 个人维护 · 中文 README

**给 Windows 用户的 DeepSeek R1 本地免安装运行包**

面向 Windows 10/11 x64 的 DeepSeek R1 预配置免安装发行包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，宣称无需全局 Python 环境与手动编译。一键启动本地浏览器 WebUI（127.0.0.1:7860）及 OpenAI 兼容 API 端点；提供便携式模型/LoRA 目录与按 VRAM 档位（8–24GB）优化的显存卸载。安装方式为发布页的单行引导命令或离线 .zip 压缩包，参数经 data/module.json 调整。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 的自包含运行环境
- GGUF/FP8 低显存量化，针对 8/12/16/24GB NVIDIA RTX GPU
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 免安装包形式，通过发布页下载引导命令或离线 zip

## 适用场景

- 在无全局 Python 环境冲突的条件下本地运行 DeepSeek R1
- 通过浏览器界面在本地与 DeepSeek R1 对话
- 在低显存 RTX 显卡上以 GGUF/FP8 量化方式运行模型

## 场景标签

`聊天机器人` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L3: **DeepSeek R1 — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**
> L11: **DeepSeek R1** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, T
> L18: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "brewermiller/deepseek-r1-portable 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 0 --> 260
    line [237, 227, 72, 7, 7]
```

2026-12-02 237 → 2026-12-06 7（-230）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `02ed59344258` · [字段定义](../../DATASET.md)*
