# sandymccann164/gpt4all-desktop-fp8-x64

⭐ 152 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/sandymccann164/gpt4all-desktop-fp8-x64) · 个人维护

**Windows x64 便携版 GPT4All 桌面发行包：本地运行 GGUF/FP8 量化模型**

面向 Windows 10/11 x64 的 GPT4All Desktop 预配置发行版（v1.4.8），自包含 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，宣称无需全局 Python 环境或手动编译即可启动。提供本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型、LoRA 与 workflow JSON 存放于单一便携目录。安装方式为 Release 页面命令或下载 .zip 离线解压；内存最低 4 GB（建议 8 GB+），针对 8–24 GB 显存的 NVIDIA RTX GPU 做显存卸载。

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

- 预捆绑 CUDA 12.8 与 Triton 的自包含 x64 运行环境
- GGUF 与 FP8 低显存量化，适配 8/12/16/24 GB NVIDIA RTX GPU
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 模型、LoRA 与 workflow JSON 集中于便携目录

## 适用场景

- 在 Windows 本地运行量化 LLM 而不配置 Python 环境
- 通过本地 API 端点接入 OpenAI 兼容客户端
- 用便携目录集中管理本地模型与 LoRA 文件

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **GPT4All Desktop** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "sandymccann164/gpt4all-desktop-fp8-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 151 --> 163
    line [162, 152]
```

2026-12-02 162 → 2026-12-03 152（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `e9bfc162d367` · [字段定义](../../DATASET.md)*
