# OmniJev/Flide

⭐ 614 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/OmniJev/Flide) · [官网](https://flide.org) · 个人维护 · 中文 README

**Jev 决策模型的推理引擎：精确状态分叉加速批量问答**

面向 Jev 类决策模型的基础推理设施，核心机制为精确状态分叉（exact state forking）：一个状态派生为多个问题，每问一次前向传播即出答案，README 称较 vLLM 与 SGLang 最高快 9.5 倍。以 Python 包与 Docker 镜像分发，提供 `/v1/systemone` 服务 API、`flide serve` 请求限制、`flide verify` 分叉校验、会话缓存、FP8/int8 量化与多前端进程选项。运行于 NVIDIA/AMD GPU 或 Apple silicon。Apache-2.0 许可，附 arXiv 论文与引用信息。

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

- 精确状态分叉：一个状态分叉为多个问题，各自一次前向传播出答案
- 提供 Jev /v1/systemone 服务 API 与 flide serve/verify 子命令
- 支持 FP8/int8 量化、会话缓存、张量并行与多前端进程
- 覆盖文本/图像/音/视频输入的数十个决策与对话模型

## 适用场景

- 批量给上万邮件打多个决策标签
- 为 Jev 类决策模型提供低延迟推理服务
- 在 agent 多步流程中复用会话状态加速下一步

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L20: Flide is fast inference infrastructure for Jev-style decision models. With exact state forking it is up to 9.5 time
> L62: Flide runs on an NVIDIA GPU under Linux or Windows WSL2, on an AMD Instinct GPU under Linux, and on a Mac with Appl
> L65: uv pip install flide

## 星数曲线

```mermaid
xychart-beta
    title "OmniJev/Flide 星数(近 23 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 490 --> 625
    line [501, 508, 525, 538, 543, 545, 550, 553, 566, 571, 577, 582, 583, 584, 589, 592, 593, 595, 596, 602, 610, 612, 614]
```

2026-11-14 501 → 2026-12-13 614（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `ec65b6c567a7` · [字段定义](../../DATASET.md)*
