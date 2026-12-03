# compiler-drift/sillytavern-extras-koboldcpp-cuda-fp8-x64

⭐ 170 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/compiler-drift/sillytavern-extras-koboldcpp-cuda-fp8-x64) · 个人维护

**Windows x64 便携包：打包 SillyTavern Extras 与 KoboldCPP CUDA 运行环境**

一个自包含的 Windows 10/11 x64 便携分发包，内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，免去全局 Python 环境冲突与手动编译。启动本地 WebUI（127.0.0.1:7860）及 OpenAI 兼容 API 端点，模型与 LoRA 以便携目录组织。安装通过发布页提供的 setup 命令或离线 .zip 解压完成。README 未含源码构建说明，需注意其对特定 NVIDIA RTX 显存的适配范围。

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

- 内置 CUDA 12.8、Triton、FlashAttention-2、GGUF/FP8 量化运行时
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 面向 8-24GB NVIDIA RTX 显存的低显存量化卸载
- 免全局 Python 环境冲突与手动 wheel 编译

## 适用场景

- 在 Windows 本地运行 SillyTavern Extras 与 KoboldCPP 而不污染 Python 环境
- 低显存 RTX 显卡上运行 FP8/GGUF 量化模型
- 以便携文件夹方式管理 checkpoints、LoRA 与工作流

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L13: **SillyTavern Extras & KoboldCPP CUDA Bundle** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distrib
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "compiler-drift/sillytavern-extras-koboldcpp-cuda-fp8-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 169 --> 179
    line [178, 170]
```

2026-12-02 178 → 2026-12-03 170（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `bb34ab80897d` · [字段定义](../../DATASET.md)*
