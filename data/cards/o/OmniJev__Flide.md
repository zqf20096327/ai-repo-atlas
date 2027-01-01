# OmniJev/Flide

⭐ 642 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/OmniJev/Flide) · [官网](https://flide.org) · 组织维护 · 中文 README

**Jev 决策模型的推理引擎，提供精确状态分叉加速**

面向 Jev 风格决策模型的推理基础设施，核心机制为 exact state forking：将一个状态分叉为多个问题，每个问题在一次前向传播中回答。提供 `/v1/systemone` API 服务，支持文本、图像、音频输入及 LoRA 适配器、FP8/int8 量化、会话缓存、张量并行等选项。运行平台为 NVIDIA GPU（Linux/WSL2）、AMD Instinct GPU 与 Apple silicon（经 MLX）。通过 PyPI 或 Docker 镜像安装，附 arXiv 论文与验证工具 `flide verify`。README 中的速度倍数均为其自行测得的对比数值。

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

- exact state forking：一个状态分叉多问题，单次前向传播回答
- 提供 `/v1/systemone` API 与 `flide serve`/`flide verify` 工具
- 支持 FP8/int8 量化、张量并行、会话缓存与多进程前端
- 支持 NVIDIA、AMD Instinct 与 Apple silicon（MLX）三类硬件

## 适用场景

- 对批量请求（如邮件分类）做决策模型的推理服务
- 部署支持图像/音频输入的决策与对话模型
- 验证自己模型上的精确分叉行为

## 场景标签

`推理引擎` `多模态` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L21: Flide is fast inference infrastructure for Jev-style decision models. With exact state forking it is up to 9.5 time
> L66: Flide runs on an NVIDIA GPU under Linux or Windows WSL2, on an AMD Instinct GPU under Linux, and on a Mac with Appl

## 星数曲线

```mermaid
xychart-beta
    title "OmniJev/Flide 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 584 --> 647
    line [589, 592, 593, 595, 596, 602, 610, 612, 614, 617, 618, 620, 621, 622, 624, 627, 629, 632, 635, 636, 640, 641, 642]
```

2026-12-03 589 → 2027-01-01 642（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a4419bd0784f` · [字段定义](../../DATASET.md)*
