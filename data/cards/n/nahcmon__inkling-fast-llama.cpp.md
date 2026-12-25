# nahcmon/inkling-fast-llama.cpp

⭐ 5 · C++ · MIT · 推送 2026-12-10 · [GitHub](https://github.com/nahcmon/inkling-fast-llama.cpp) · [官网](https://huggingface.co/nahcmon/Inkling-2-Mini-native-GGUF) · 个人维护

**在单张 12 GB GPU 上运行 Inkling-2-Mini 的 llama.cpp 定制版**

一个 llama.cpp fork 加 Windows 一键启动脚本，针对 Inkling-2-Mini 模型提供三种预设：Fast（9.24 GB 量化，128k 上下文、8 并发聊天共享 KV cache）、Lossless 与 Exact（保留原始 NVFP4/FP8 专家权重，与 float 数学结果 top-1 一致率 98-99%）。首次运行自动编译引擎（10-30 分钟）、从 Hugging Face 下载缺失文件并启动带 Web UI 的服务器。支持图像输入、多种自定义 CUDA 内核优化与自转换 GGUF 权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Fast 预设：9.24 GB 量化完全驻留 VRAM，128k 上下文、8 并发、约 88 tok/s
- Lossless/Exact 模式保留原始专家权重，与 float 参考 top-1 一致率 98.3%/99.0%
- 专家 cache、页锁定内存、融合内核等 CUDA 层优化
- 默认支持图像输入，可下载或自行转换 GGUF 权重

## 适用场景

- 在单张 12 GB 消费级 NVIDIA GPU 上本地运行 Inkling-2-Mini
- 同时跑多个本地聊天会话并控制显存占用
- 需要高精度量化（低 KLD 偏差）的本地推理部署

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: A llama.cpp fork plus a one-click launcher that runs Inkling-2-Mini
> L4: on one 12 GB NVIDIA GPU in three presets, all with image input:
> L21: The first run builds the engine (10-30 minutes). Every run asks which preset to use, offers to download the files

## 星数曲线

```mermaid
xychart-beta
    title "nahcmon/inkling-fast-llama.cpp 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-22", "2026-12-25"]
    y-axis "stars" 4 --> 7
    line [6, 5, 5]
```

2026-12-12 6 → 2026-12-25 5（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `bb0bb32b7c60` · [字段定义](../../DATASET.md)*
