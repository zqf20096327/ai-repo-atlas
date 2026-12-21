# saadkamal/monstarx-studio

⭐ 18 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/saadkamal/monstarx-studio) · [官网](https://monstarx.com) · 个人维护

**在 Mac/Windows 上从文件夹加载本地模型并附带适配器的聊天客户端与本地 OpenAI API**

面向制作或修改模型的人群的桌面应用：从文件夹加载 MLX（Mac）或 GGUF（Windows）模型，可叠加 LoRA 适配器，提供聊天窗口与监听 127.0.0.1:8080/v1 的本地 OpenAI 兼容 API。内置 30 个 Hugging Face 模型下载列表并校验 checksum；首次启动自动下载 pinned 版本的 mlx-lm（Mac）或按显卡选择 CUDA/Vulkan/CPU 版 llama.cpp（Windows），无需终端操作。提供 Qwen4 35B 内存节省预设、OpenRouter 托管模型接入与本地/托管对比、附件文件阅读、26 种语言界面。声明仅供实验与研究用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 从本地文件夹加载模型并可叠加适配器，加载前校验适配器与基础模型匹配
- 本地 OpenAI 兼容 API，无论客户端请求什么模型名都返回已加载模型
- Mac/Windows 各自自动安装 pinned 引擎（mlx-lm / 按显卡选择 CUDA/Vulkan/CPU 的 llama.cpp）
- Qwen4 35B 内存节省预设：从 SSD 按需读取专家权重

## 适用场景

- 在无终端命令行的图形界面里运行带 LoRA 适配器的微调模型
- 为其他 OpenAI 兼容应用提供本地模型 API 服务
- 在 48GB 内存 Mac 上用内存节省预设运行大参数模型
- 把本地模型回答与 OpenRouter 托管模型并排对比

## 场景标签

`推理引擎` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: MonstarX Studio is for people who make or modify models: fine-tunes, adapters, mixed-precision builds and architectu
> L53: - **Installs its own engine.** On a Mac, the first launch downloads Python and a pinned build of mlx-lm into the ap
> L57: - **Serves a local API.** While a model is loaded, any app that speaks the OpenAI API can use it at `http://127.0.0

## 星数曲线

```mermaid
xychart-beta
    title "saadkamal/monstarx-studio 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 3 --> 19
    line [4, 6, 15, 17, 18]
```

2026-12-16 4 → 2026-12-21 18（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `ae8fda3f7285` · [字段定义](../../DATASET.md)*
