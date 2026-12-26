# bartosl/aultrai

⭐ 4 · C++ · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/bartosl/aultrai) · [官网](https://forcecode.sk) · 组织维护

**单文件 Vulkan LLM 运行时：让 35B 级模型在集成显卡上运行**

单一原生 C++20/Vulkan 可执行文件，读取 GGUF 模型并从同一进程提供 Web UI 与 OpenAI 兼容 API；权重可留在磁盘流式读取，层可在 GPU/CPU 间拆分，使 35B 级 MoE 模型在 Radeon 780M 集成显卡上运行。面向想在 AMD GPU 上本地运行 LLM、无需 Python/CUDA/框架栈的用户。Windows 提供免安装二进制，Linux 通过 build_linux.sh 从源码构建；运行时不捆绑也不下载模型，用户需自备 GGUF 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一可执行文件，无 Python/CUDA/推理库依赖
- 权重磁盘流式读取，支持模型大于显存的场景
- 同一进程提供 Web UI 与 OpenAI 兼容 API
- 原生支持多种 GGUF 架构与混合量化格式

## 适用场景

- 在集成 Radeon 显卡上本地运行 35B 级 MoE 模型
- 本地部署 OpenAI 兼容推理 API 供其他应用调用
- 在超出显存容量的 GGUF 模型上运行推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: |**What it is**|one native C++20 / Vulkan executable - model graph, kernels, quantization codecs and memory layout 
> L154: supported yet. GGUF only; no model files are bundled - the engine is a runtime,

## 星数曲线

```mermaid
xychart-beta
    title "bartosl/aultrai 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6fa0edba7143` · [字段定义](../../DATASET.md)*
