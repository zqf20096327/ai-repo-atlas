# mehbul/strata

⭐ 10 · Rust · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/mehbul/strata) · 个人维护

**在 16 GB AMD 显卡上运行 35B MoE 模型的本地推理引擎**

面向 Windows + ROCm 的 Rust 推理引擎：自行读取 GGUF 模型文件，将权重分配到 VRAM 与系统内存，通过实测调优放置策略，选取适配显存的上下文窗口，并在对话超长时用模型自写摘要压缩上下文。启动并管理 llama.cpp 计算进程，对外提供 OpenAI 兼容 API 与 Web 控制台，支持从 Ollama 注册表与 Hugging Face 拉取模型，可被 OpenAI 兼容的 coding agent 驱动。矩阵乘法内核来自 llama.cpp，安装脚本会获取 ROCm 运行时并检查 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 GGUF 并求解权重在 VRAM 与系统内存间的放置，按实测调优
- 上下文压缩：超窗对话以模型自写摘要替换中段，固定切割点复用 KV 缓存
- 提供 OpenAI 兼容 API、Web 控制台与 Ollama 风格 CLI
- 支持 dense、hybrid state-space 与 MoE 架构，可拉取 Ollama/Hugging Face 模型

## 适用场景

- 在 16 GB AMD Radeon 显卡上本地运行 35B MoE 模型做推理服务
- 为 coding agent 提供本地 OpenAI 兼容模型后端
- 长对话场景下控制 KV 缓存显存占用并自动压缩历史

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: Strata reads the model file itself, works out where its weights should sit across
> L14: VRAM and system RAM, starts and owns the llama.cpp compute process, and serves an
> L15: OpenAI-compatible API plus a web console. It configures itself for whatever

## 星数曲线

```mermaid
xychart-beta
    title "mehbul/strata 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-28 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `3e3a23c8c57a` · [字段定义](../../DATASET.md)*
