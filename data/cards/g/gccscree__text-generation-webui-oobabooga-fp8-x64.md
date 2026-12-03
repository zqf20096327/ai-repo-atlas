# gccscree/text-generation-webui-oobabooga-fp8-x64

⭐ 166 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/gccscree/text-generation-webui-oobabooga-fp8-x64) · 个人维护

**Windows x64 免安装分发版：本地运行 LLM 文本生成 WebUI**

该仓库提供 Text Generation WebUI (Oobabooga) v2.3.3 的预配置 Windows 10/11 x64 免安装包，捆绑 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，声称无需全局 Python 环境或手动编译 C++ wheel 即可启动。运行后在 127.0.0.1:7860 提供浏览器界面，同时启动 OpenAI 兼容 API 端点；模型检查点、LoRA 与 workflow JSON 存放在便携目录中。安装方式为发布页安装命令或下载 .zip 解压运行。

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

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 的 Windows x64 免安装分发
- GGUF 与 FP8 低显存量化，面向 8–24GB NVIDIA RTX 显卡
- 一键启动本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点
- 便携式模型/LoRA 目录组织检查点与 workflow JSON

## 适用场景

- 在 Windows 本地运行文本生成模型的网页界面
- 通过 OpenAI 兼容 API 端点在本地调用模型
- 在有限显存的 RTX 显卡上以量化方式加载模型

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L13: **Text Generation WebUI (Oobabooga)** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bun
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "gccscree/text-generation-webui-oobabooga-fp8-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 165 --> 173
    line [172, 166]
```

2026-12-02 172 → 2026-12-03 166（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `362b038de708` · [字段定义](../../DATASET.md)*
