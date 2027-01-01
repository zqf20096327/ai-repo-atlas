# kamalesh404/UnrestrictedLLM

⭐ 12 · Python · MIT · 推送 2026-09-20 · [GitHub](https://github.com/kamalesh404/UnrestrictedLLM) · 个人维护

**本地或云端运行无审查开源 LLM 的推理管理工具**

以 Python 包形式提供的推理管理工具：在自有硬件或云（RunPod/Modal/Lambda）上运行社区微调的开源模型（Dolphin、Airoboros、OpenHermes 等），支持 llama.cpp、Transformers、Ollama 及任意 OpenAI 兼容 API 多后端，通过 CLI、Web UI 与 Python API 使用，并暴露 OpenAI 兼容端点供调用。要求 Python 3.9+，可 pip 安装或 Docker 部署。README 注明模型列表面向 4GB VRAM 选取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多后端：llama.cpp、Transformers、Ollama、OpenAI 兼容 API
- OpenAI 兼容 API 端点（/v1/chat/completions）
- CLI + Web UI + Python API 三种使用方式
- 云部署示例：Modal serverless 与 RunPod

## 适用场景

- 在本地 GPU 上运行微调后的开源模型
- 把本地模型以 OpenAI 兼容 API 提供给其他工具调用
- 在 RunPod/Modal 等按需租用 GPU 上部署推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: UnrestrictedLLM is a **privacy-first tool** for running uncensored open-source language models on **your own hardwa
> L19: - 🚀 **Multiple backends** — llama.cpp, Transformers, Ollama, or any OpenAI-compatible API

## 星数曲线

```mermaid
xychart-beta
    title "kamalesh404/UnrestrictedLLM 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-03 10 → 2027-01-01 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a85ef0e9a3ad` · [字段定义](../../DATASET.md)*
