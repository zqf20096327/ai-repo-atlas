# ITERFORM/Limbo

⭐ 3 · Cuda · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/ITERFORM/Limbo) · 组织维护

**面向消费级硬件的 C++20/CUDA 从零实现 LLM 推理引擎**

Limbo 是一个独立实现的推理引擎，自行承担 GGUF 加载校验、量化计算、CPU/GPU 显存与内存放置、注意力与循环状态、投机解码，并提供 OpenAI 兼容 HTTP 服务；推理路径中不嵌入其他推理框架、不含 Python、不做外部引擎前向。README 给出 Linux 下 make 构建/安装方式、支持模型架构表，以及在 RTX 4060 Ti 16GB 目标机上的吞吐、长上下文（最高 262,144 上下文）、投机解码与 agent 任务的实测数据，并列出已知限制。定位为作者 agent 系统谱系（MazeMaker/Ariadne）中负责模型执行的第三套系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 CPU/GPU 内存规划，可在超出 VRAM 容量的文件上运行（专家放置于 pinned RAM/硬盘）
- 多来源投机解码（MTP、n-gram、DFlash2/DSpark drafter），每周期择优且逐草稿验证
- 内置 OpenAI 兼容 HTTP 服务，-hf 参数自动查找/下载/哈希校验 GGUF
- CPU 参考实现与 llama.cpp oracle 逐位对照的验证机制

## 适用场景

- 在 16GB 级消费显卡上本地运行 27B-35B 量化模型
- 搭建本地 OpenAI 兼容 API 供 agent 应用调用
- 需要长上下文（26 万 token 级）的本地推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: Limbo is an independent C++20/CUDA inference engine for constrained hardware. It owns the whole path of a model: GGU
> L11: and an OpenAI-compatible server. No embedded inference framework, no Python in the inference path, no external engi
> L47: Requirements: Linux, a C++20 compiler, GNU Make, and for GPU execution CUDA Toolkit 12 or newer with an NVIDIA GPU 
> L52: make -j6 tools     # engine, servers and tools

## 星数曲线

```mermaid
xychart-beta
    title "ITERFORM/Limbo 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `12524a1d6e5f` · [字段定义](../../DATASET.md)*
