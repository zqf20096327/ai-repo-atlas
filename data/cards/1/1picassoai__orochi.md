# 1picassoai/orochi

⭐ 26 · C++ · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/1picassoai/orochi) · [官网](https://orochi.juvina.ai) · 个人维护 · 中文 README

**纯 C++17 + Vulkan 的本地 LLM 推理引擎，面向 8-16 GB 消费级 GPU**

单二进制（约 2.3 MB）的本地大模型推理引擎：读取 .gguf 格式模型，通过 Vulkan 1.2 计算着色器在消费级 GPU 上运行 30B 稠密与 35B MoE 模型，不依赖 CUDA 与 Python。启动后在内置 Web Chat UI 之外提供 OpenAI（/v1/*）与 Ollama（/api/*）兼容 API，可将 Cline、Cursor、Aider、Open WebUI 等客户端指向该端点。提供 Linux/Windows 预编译二进制下载，亦可用 g++ 从源码构建；技术细节记录在 GitHub Wiki。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 C++17 + Vulkan 1.2 单二进制，零 CUDA、零 Python
- 读取 .gguf 模型，在 8 GB GPU 上运行 30B 稠密 / 35B MoE 模型
- 提供 OpenAI 与 Ollama 兼容 API 及内置 Web Chat UI
- 支持 /api/switch 无泄露模型热切换

## 适用场景

- 在没有 CUDA 工具链的机器上本地运行大模型推理
- 为 Cline/Cursor/Aider 等编码客户端提供本地 OpenAI 兼容端点
- 用 Ollama 兼容 API 接入 Open WebUI 等前端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: > **One pure C++17 + Vulkan 1.2 binary (~2.3 MB). Zero CUDA. Zero Python. Zero speculative-decoding tricks.** Point 
> L30: Opens the built-in **Web Chat UI** (`http://127.0.0.1:8080`) plus **OpenAI (`/v1/*`)** and **Ollama (`/api/*`)** co

## 星数曲线

```mermaid
xychart-beta
    title "1picassoai/orochi 星数(近 9 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 28
    line [5, 13, 15, 20, 23, 24, 25, 26, 26]
```

2026-12-18 5 → 2026-12-26 26（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a7b474ff7707` · [字段定义](../../DATASET.md)*
