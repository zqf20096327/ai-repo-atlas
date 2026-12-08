# Manohar20006/siphon.cpp

⭐ 11 · C++ · MIT · 推送 2026-10-28 · [GitHub](https://github.com/Manohar20006/siphon.cpp) · [官网](https://manohar20006.github.io/siphon.cpp/) · 个人维护

**在 6 GB 显存笔记本上本地运行 Qwen3.6 35B MoE 的推理引擎**

llama.cpp 的 CUDA 定制分支，目标是让 MoE 大模型在低显存硬件上运行。核心机制：通过 NVIDIA GDS/cuFile 从 SSD 按需流式读取 MoE 专家权重、保留热专家的 VRAM 缓存、用基于路由 traces 的静态 pinned-RAM 专家套件、TQ3 压缩 FlashAttention 处理长上下文。通过 llama-server 提供 Web 聊天与 OpenAI 兼容 API，可接入 OpenCode 等编码工具。限制：Linux/CUDA 优先，Windows 未作为主要目标；模型 GGUF 需自行下载；性能依赖 SSD 速度与散热。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SSD 按需流式加载 MoE 专家权重（GDS/cuFile），降低 VRAM 与 RAM 占用
- 提供 Web 聊天界面与 OpenAI 兼容 API（默认端口 8090）
- 附带多个静态专家套件文件（2048–10240）与逐项可调的环境变量配置
- 配套桌面应用 LocalMind 可一键安装引擎并下载模型

## 适用场景

- 在低显存笔记本 GPU 上本地运行 35B 级 MoE 模型
- 为本地编码 agent 提供本地 OpenAI 兼容 API 后端
- 无独显的 PC 通过 LocalMind 运行该引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: `siphon.cpp` is a CUDA-focused `llama.cpp` fork built for one practical goal:
> L23: machine becomes unusable, `siphon.cpp` streams MoE experts from SSD on demand with
> L34: - Runs through the normal `llama-server` web UI.

## 星数曲线

```mermaid
xychart-beta
    title "Manohar20006/siphon.cpp 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-05 10 → 2026-12-08 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `b68a3435aca9` · [字段定义](../../DATASET.md)*
