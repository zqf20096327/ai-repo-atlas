# saddle-jetty/dify-ai-webui

⭐ 189 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/saddle-jetty/dify-ai-webui) · 个人维护 · 中文 README

**面向 Windows 用户的预配置本地 AI 运行环境便携发行包**

自称是为 Windows 10/11 x64 预配置的自包含发行包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，声称无需全局 Python 环境或手动编译 C++ wheel 即可直接启动。提供本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型、LoRA 与 workflow JSON 存放于便携目录。安装方式为门户页的 setup 命令或下载 zip 压缩包解压运行。README 未给出源码构建说明，配置经 config/settings.json 调整。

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

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 的免安装便携包
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- GGUF 与 FP8 低显存量化运行时，面向 8–24GB NVIDIA RTX 显卡
- 模型/LoRA/workflow 集中于单一便携目录

## 适用场景

- 在 Windows 机器上免配置直接运行本地 AI 工作流
- 避免 Python 环境与编译依赖冲突的便携部署
- 在低显存 NVIDIA 显卡上以量化方式运行模型

## 场景标签

`工作流自动化` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L13: **Dify AI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Trito
> L17: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "saddle-jetty/dify-ai-webui 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 188 --> 198
    line [197, 189]
```

2026-12-02 197 → 2026-12-03 189（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 low · 依据 README sha `9e69c83d5678` · [字段定义](../../DATASET.md)*
