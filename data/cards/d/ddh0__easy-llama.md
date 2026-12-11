# ddh0/easy-llama

⭐ 106 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/ddh0/easy-llama) · 个人维护

**封装 llama.cpp 的 Python 库：本地运行 GGUF 大模型推理**

easy-llama 是包装 llama.cpp C/C++ API（libllama）的 Python 包，用于在本地设备加载 GGUF 模型进行文本生成与对话。使用前提为 Python 3.9–3.15 及一份自行编译或从 llama.cpp 自动发布页下载的 libllama 共享库，并通过 LIBLLAMA 环境变量指定其路径。README 提供单 token 评估、文本补全、聊天与 GPU 层卸载（n_gpu_layers）示例；GPU 加速要求 llama.cpp 编译时启用对应后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 包装 llama.cpp 的 libllama C/C++ API，加载 GGUF 模型本地推理
- 通过 LIBLLAMA 环境变量指向编译或预编译的共享库
- 支持将模型层卸载到 GPU（n_gpu_layers 可调）
- 提供单 token 评估、补全、聊天等可运行示例

## 适用场景

- 在本地设备上用 Python 生成文本或运行对话模型
- 已有编译好的 llama.cpp 共享库，想在 Python 中调用
- 有 GPU 时将模型卸载到 GPU 提升推理吞吐

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: This repository provides **easy-llama**, a Python package which serves as a wrapper over the C/C++ API (`libllama`) 
> L27: To use easy-llama, you will need Python (any version 3.9 – 3.15) and a compiled `libllama` shared library file.

## 星数曲线

```mermaid
xychart-beta
    title "ddh0/easy-llama 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 105 --> 107
    line [106, 106]
```

2026-11-12 106 → 2026-12-11 106（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `937b90c79a59` · [字段定义](../../DATASET.md)*
