# OmniJev/Flide

⭐ 629 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/OmniJev/Flide) · [官网](https://flide.org) · 组织维护 · 中文 README

**Jev 决策模型的高性能推理引擎，供 LLM 应用加速决策请求**

面向 Jev 风格决策模型的推理基础设施，核心机制为 exact state forking：一个状态分叉出多个问题，各自一次前向传播完成回答，并通过 `/v1/systemone` API 对外服务。支持文本、图像、音频输入及 LoRA、FP8/int8 量化、会话缓存、张量并行等选项。运行于 Linux/WSL2 的 NVIDIA GPU、AMD Instinct GPU 与 Apple silicon（经 MLX）。以 PyPI 包与 Docker 镜像分发，Apache-2.0 许可，附 arXiv 论文。README 未声明需编译源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- exact state forking：一次前向传播回答多个问题
- 提供 /v1/systemone 服务 API 与 flide serve/verify 命令
- 支持 FP8/int8 量化、LoRA、张量并行与会话缓存
- 覆盖 NVIDIA、AMD Instinct 与 Apple silicon（MLX）

## 适用场景

- 对批量决策类请求（如邮件分类）做低延迟推理服务
- 在单张 GPU 上并行服务多个决策模型
- 验证自有模型与请求的分叉等价性（flide verify）

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L20: Flide is fast inference infrastructure for Jev-style decision models. With exact state forking it is up to 9.5 time
> L63: Flide runs on an NVIDIA GPU under Linux or Windows WSL2, on an AMD Instinct GPU under Linux, and on a Mac with Appl
> L73: See the docs for every model, images, the API and all options. On an AMD GPU, install the ROCm build of PyTorch fir

## 星数曲线

```mermaid
xychart-beta
    title "OmniJev/Flide 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 560 --> 635
    line [566, 571, 577, 582, 583, 584, 589, 592, 593, 595, 596, 602, 610, 612, 614, 617, 618, 620, 621, 622, 624, 627, 629]
```

2026-11-25 566 → 2026-12-24 629（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `30ec9f2d3c52` · [字段定义](../../DATASET.md)*
