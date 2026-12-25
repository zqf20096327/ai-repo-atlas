# 1picassoai/orochi

⭐ 26 · C++ · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/1picassoai/orochi) · [官网](https://orochi.juvina.ai) · 个人维护 · 中文 README

**纯 C++17/Vulkan 的本地 LLM 引擎，8GB GPU 跑大模型**

以单个 <1MB 二进制发布的本地 LLM 推理引擎，纯 C++17 与 Vulkan 1.2 实现，含 20 个 GLSL 计算着色器，Windows 与 Linux 可用，不依赖 CUDA 与 Python。读取本地 .gguf 文件或 Hugging Face 仓库，启动本地 Web Chat UI 并开放 OpenAI 兼容 API（http://127.0.0.1:8080/v1），供 Cline、Cursor、Aider、Open WebUI 等工具接入；官方给出在 8GB RTX 3070 上运行 30B/35B 模型的速度与 262K 上下文数据。亦可从源码构建（g++ 与 Vulkan 1.2）。许可为 GNU AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 C++17 + Vulkan 1.2，单二进制 <1MB，零 CUDA 零 Python
- 读取任意本地 .gguf 或 Hugging Face 仓库
- 内置 Web Chat UI 与 OpenAI 兼容 API（/v1）
- 8GB GPU 上以 262K 上下文运行，附 164 任务 CSV 实测数据

## 适用场景

- 在消费级 8GB GPU 上本地运行 Qwen、Gemma 等模型
- 为 Cline/Cursor/Aider 提供本地 OpenAI 兼容推理后端
- 搭配 Open WebUI 搭建本地聊天界面

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12:  Single &lt;1 MB open-source C++17 + Vulkan 1.2 binary for Windows &amp; Linux &middot; Zero CUDA &middot; Zero Pyt
> L33: Point `orochi run` at any local `.gguf` (Meta `Muse-Glimmer-1.5-30B`, `Qwen3.5-35B-A3B`, etc.) or Hugging Face repo

## 星数曲线

```mermaid
xychart-beta
    title "1picassoai/orochi 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3 --> 28
    line [5, 13, 15, 20, 23, 24, 25, 26]
```

2026-12-18 5 → 2026-12-25 26（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `50e42caced78` · [字段定义](../../DATASET.md)*
