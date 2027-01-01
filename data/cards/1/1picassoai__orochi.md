# 1picassoai/orochi

⭐ 46 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/1picassoai/orochi) · [官网](https://orochi.juvina.ai) · 个人维护 · 中文 README

**消费级 8-16 GB GPU 上运行 30B/35B LLM 的 C++17 Vulkan 推理引擎**

以单个约 2.3 MB 纯 C++17 + Vulkan 1.2 二进制发布的本地 LLM 推理引擎，读取 .gguf 模型权重，通过 NVMe 到 VRAM 的直接流式加载避免主机内存镜像，支持张量并行/流水线并行的多 GPU 运行。启动后提供内置 Web Chat UI 及 OpenAI 与 Ollama 兼容 API，可对接编码 Agent 与前端。提供 Linux/Windows 预编译二进制与 Ubuntu 源码构建路径，构建仅依赖系统 Vulkan 开发包。Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 C++17 + Vulkan 1.2 单二进制，声明不依赖 CUDA 与 Python
- 支持 8-16 GB 消费级 GPU 运行 30B 稠密与 35B MoE 模型，提供实测 tok/s 数据表
- 多 GPU 张量/流水线并行（--tp/--pp）与 O_DIRECT 主机零镜像权重加载
- 提供 OpenAI /v1/* 与 Ollama /api/* 兼容 API 及内置 Web Chat UI

## 适用场景

- 在 8 GB 显存的消费级显卡上本地运行 30B 级模型
- 为 Cline/Cursor/Aider 等编码 Agent 提供本地推理后端
- 在 VRAM 大于主机内存的多 GPU 机器上加载超大模型
- 用 Open WebUI 等前端接入本地模型对话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: > **One pure C++17 + Vulkan 1.2 binary (~2.3 MB). Zero CUDA. Zero Python. Zero speculative-decoding tricks.** Point 
> L30: Opens the built-in **Web Chat UI** (`http://127.0.0.1:8080`) plus **OpenAI (`/v1/*`)** and **Ollama (`/api/*`)** co

## 星数曲线

```mermaid
xychart-beta
    title "1picassoai/orochi 星数(近 12 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1 --> 50
    line [5, 13, 15, 20, 23, 24, 25, 26, 29, 44, 46, 46]
```

2026-12-18 5 → 2027-01-01 46（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `530b04678ff0` · [字段定义](../../DATASET.md)*
