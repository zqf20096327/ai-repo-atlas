# 1picassoai/orochi

⭐ 53 · C++ · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/1picassoai/orochi) · 组织维护 · 中文 README

**单二进制 C++17 本地 LLM 推理引擎，CPU 无 GPU 可跑百亿级模型**

纯 C++17 编写的独立推理引擎与服务器，无 Python 运行时依赖，单二进制内置 OpenAI /v1/chat/completions、Anthropic /v1/messages 与 Ollama 兼容 API 及 Web UI。CPU 路径要求 g++/clang++ 与 make 源码编译，支持 AVX-512/AVX2/NEON；GPU 路径支持 Vulkan 1.2 与 Metal 4 后端。README 提供多模型在各硬件组合上的实测解码速度表，模型以 GGUF 格式加载。Apache-2.0 许可，构建问题通过 GitHub issue 获取支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制内置 OpenAI、Anthropic、Ollama 三种兼容 API 与 Web UI
- CPU-only 路径 0 GB VRAM 运行 106B 模型（README 称 25-30 tok/s）
- 支持 Vulkan 1.2（Linux/Windows）与 Metal 4（Apple Silicon）GPU 后端
- Claude Code 可通过环境变量直接接入

## 适用场景

- 无 GPU 的服务器上本地运行大模型推理
- 把 Claude Code 等客户端指向本地引擎替代云端 API
- 在 Apple Silicon 或 AMD/RTX 显卡上跑 GGUF 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L16: OROCHI is a standalone Pure C++17 inference engine and server with zero Python runtime dependencies. It ships with 
> L22: ### 1. Pure CPU (`orochi-cpu`, 0 GB VRAM)
> L37: ./build/orochi serve ./model.gguf --port 8080

## 星数曲线

```mermaid
xychart-beta
    title "1picassoai/orochi 星数(近 12 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1 --> 50
    line [5, 13, 15, 20, 23, 24, 25, 26, 29, 44, 46, 46]
```

2026-12-18 5 → 2027-01-02 46（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a8fda737e72b` · [字段定义](../../DATASET.md)*
