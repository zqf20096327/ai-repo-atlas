# saadkamal/monstarx-studio

⭐ 22 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/saadkamal/monstarx-studio) · [官网](https://monstarx.com) · 个人维护

**在 Mac/Windows 上从文件夹运行本地模型并提供 OpenAI 兼容 API 的聊天应用**

面向制作或修改模型的人群（微调、adapter、混合精度构建、新架构模型）的本地模型运行应用：从文件夹加载 MLX（Mac）或 GGUF（Windows）模型，可挂接 LoRA adapter，经聊天窗口对话并提供 127.0.0.1:8080 的 OpenAI 兼容 API。提供 Memory Saver 让 MoE 大模型在 5/10/15 GB 内存档位下运行（专家权重从 SSD 读取），带 draft model 加速与 smaller batches 选项。首启自动安装 Python 与 pinned 的 mlx-lm（Mac）或 llama.cpp（Windows，按显卡选 CUDA/Vulkan/纯处理器版本），支持 Mac App Store、Microsoft Store 与 GitHub 发布包分发。声明仅供实验与研究使用。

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

- 本地 OpenAI 兼容 API（127.0.0.1:8080/v1），请求任意模型名都返回已加载模型（含 adapter）
- Memory Saver：MoE 模型在 5/10/15 GB 内存档位运行，专家权重按需从 SSD 读取
- 首启自动安装引擎：Mac 装 Python+mlx-lm，Windows 按显卡装 CUDA/Vulkan/处理器版 llama.cpp
- 跨网络发现 LM Studio、Ollama 及其他 OpenAI 兼容服务器，可选共享本机模型（需访问密钥）

## 适用场景

- 无需终端命令行参数即可加载带 adapter 的基础模型并对话
- 在内存有限的 Apple silicon Mac 上运行大型 MoE 模型
- 用本地 API 给其他支持 OpenAI API 的应用提供模型
- 通过 OpenRouter 托管模型与本地模型对比评测回答质量

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L83: - **Serves a local API.** While a model is loaded, any app that speaks the OpenAI API can use it at `http://127.0.0
> L79: - **Installs its own engine.** On a Mac, the first launch downloads Python and a pinned build of mlx-lm into the ap

## 星数曲线

```mermaid
xychart-beta
    title "saadkamal/monstarx-studio 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 3 --> 23
    line [4, 6, 15, 17, 18, 20, 21, 22, 22]
```

2026-12-16 4 → 2026-12-27 22（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `3f5fc5082fcf` · [字段定义](../../DATASET.md)*
