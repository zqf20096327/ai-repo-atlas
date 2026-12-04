# OmniJev/Flide

⭐ 592 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/OmniJev/Flide) · [官网](https://flide.org) · 个人维护

**面向 Jev 决策模型的推理引擎，提供精确状态分叉加速**

Flide 是针对 Jev 风格决策模型的推理基础设施，核心机制为精确状态分叉（exact state forking）：一个状态分叉出多个问题，各自在一次前向传播中给出回答。以 `/v1/systemone` API 对外提供服务，支持会话缓存、批量不变输出、FP8/int8 量化、张量并行与多进程前端。运行于 NVIDIA GPU（Linux/WSL2）、AMD Instinct（Linux，需 ROCm 版 PyTorch）与 Apple silicon（通过 MLX）。PyPI 安装并提供 Docker 镜像，附 arXiv 论文。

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

- 精确状态分叉：一个状态派生的多个问题各在一次前向传播中回答
- 提供 /v1/systemone 服务 API，支持单请求最多 256 个选项
- --vllm-kv 复用 vLLM 已驻留 GPU 的权重键值
- 支持 LoRA 多适配器共载、FP8/int8 量化与张量并行

## 适用场景

- 对大批量对象逐条回答多个决策问题（如 10,000 封邮件各打 8 个标签）
- 为 LLM agent 的每一步推理提供决策模型服务
- 在自有模型上用 flide verify 验证精确分叉行为

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L15: Flide is fast inference infrastructure for Jev-style decision models. With exact state forking it is up to 9.5 time
> L54: Flide runs on an NVIDIA GPU under Linux or Windows WSL2, on an AMD Instinct GPU under Linux, and on a Mac with Appl
> L57: uv pip install flide

## 星数曲线

```mermaid
xychart-beta
    title "OmniJev/Flide 星数(近 24 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 0 --> 650
    line [4, 7, 8, 29, 358, 445, 475, 489, 501, 508, 525, 538, 543, 545, 550, 553, 566, 571, 577, 582, 583, 584, 589, 592]
```

2026-10-30 4 → 2026-12-04 592（+588）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `38a551265e13` · [字段定义](../../DATASET.md)*
