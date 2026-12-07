# omgitsbase/llmash

⭐ 37 · C++ · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/omgitsbase/llmash) · 个人维护

**兼容 Ollama 的本地 LLM 推理服务器与命令行（Windows/Linux）**

面向 Windows 与 Linux 的 Ollama 兼容服务器与命令行工具：保留 Ollama 的命令、API 与模型存储格式，替换底层运行时与推测解码 drafter，安装时将 ollama 设为别名。运行时按硬件选择：NVIDIA Turing 及以后、驱动 580+ 使用其 CUDA 13 构建并启用自定义内核、MTP 与投机解码，其余回退到上游 llama.cpp 的 Vulkan 或 CPU 构建，模型载入系统内存。提供安装脚本、服务化运行（Linux systemd、Windows 托盘应用）与 llmash pull 模型获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ollama 兼容：保留其命令、API 与模型存储，ollama 作为别名
- 自带 CUDA 13 运行时，支持自定义内核、MTP 头与投机解码
- 无 NVIDIA 卡时回退上游 llama.cpp 的 Vulkan/CPU 构建
- README 内附可复现的基准脚本 bench/bench.py 与 bench_batch.py

## 适用场景

- 在本机以 Ollama 命令与 API 运行本地 LLM
- 在 NVIDIA 显卡上做单流与多流解码推理服务
- 作为后台服务为 agent 长对话与旁路调用提供推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: An Ollama-compatible server and command line for Windows and Linux
> L13: It keeps Ollama's commands, API and model store. It replaces the
> L40: starts the server. An NVIDIA card from Turing (GTX 16, RTX 20) on with driver

## 星数曲线

```mermaid
xychart-beta
    title "omgitsbase/llmash 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 29 --> 38
    line [30, 37, 37]
```

2026-11-07 30 → 2026-12-07 37（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `aaa7f28220ec` · [字段定义](../../DATASET.md)*
