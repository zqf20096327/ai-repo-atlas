# Topurrra/vkllm

⭐ 4 · C · 推送 2026-12-31 · [GitHub](https://github.com/Topurrra/vkllm) · [官网](https://topurrra.github.io/vkllm/) · 个人维护

**零依赖 C11 Vulkan 本地 LLM 推理引擎，面向普通 PC**

用 C11 与 Vulkan 编写的本地语言模型推理引擎，编译为单个约 1 MB 可执行文件，运行时不依赖 Python，也不依赖 llama.cpp/PyTorch/ONNX。以内存映射方式读取 .vklm 模型文件，CPU（AVX2/AVX-VNNI/ARM64 NEON）与 Vulkan 1.2 GPU 均可运行，MoE 模型采用 GPU 跑稠密层与热专家缓存、CPU 并行跑其余部分。提供 --pull 下载、--auto 自动配置、--serve 本地 OpenAI/Anthropic API 服务器、MCP 工具与 JEV 决策模式。Windows 提供预编译二进制，Linux/macOS 用 make 编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件约 1 MB，运行时零依赖（无 Python/llama.cpp/PyTorch/ONNX）
- MoE 混合推理：GPU 稠密层+热专家缓存，CPU 并行执行其余
- --serve 提供 OpenAI 与 Anthropic 兼容 API（含 Claude Code 可用）
- --auto 按 CPU/RAM/GPU/VRAM 自动设置运行参数

## 适用场景

- 在没有独立 GPU 或显存有限的 PC 上本地跑 MoE 大模型
- 给 Claude Code 或 OpenAI 客户端提供本地推理后端
- 把模型决策任务交给 JEV 决策模型批量执行

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A small inference engine for language models on ordinary PCs: C11 plus a Vulkan GPU backend, one ~1 MB program (`bin
> L118: `bin\vkllm.exe -m qwen3.5-4b.vklm --serve` starts an HTTP server on `127.0.0.1:8080` (`--serve 0.0.0.0:9000`, `--p

## 星数曲线

```mermaid
xychart-beta
    title "Topurrra/vkllm 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-19", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-17 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `57ed62a64064` · [字段定义](../../DATASET.md)*
