# OmniJev/Flide

⭐ 636 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/OmniJev/Flide) · [官网](https://flide.org) · 个人维护

**Jev 决策模型的快速推理引擎，服务 /v1/systemone API**

Flide 为 Jev 风格决策模型提供推理基础设施，核心机制是 exact state forking：将一个状态分叉为多个问题，每个问题在一次前向传播中回答，README 称比 vLLM 与 SGLang 快至多 9.5 倍。支持文本、图像、音频输入与数十个模型家族，提供 --quantize、--session-cache-gb、--batch-invariant、张量并行等选项，通过 uv 安装或 Docker 镜像运行，依赖 NVIDIA/AMD GPU 或 Apple silicon，Apache-2.0 许可。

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

- exact state forking：一个状态分叉多问，一次前向各得答案
- 支持文本、图像、音频输入与数十个决策模型家族
- 提供 FP8/int8 量化、会话缓存与 batch-invariant 选项
- 服务 Jev /v1/systemone API，支持单请求体多请求

## 适用场景

- 为 Jev 决策模型部署低延迟推理服务
- 批量打标场景：28 秒内回答一万封邮件各八个问题
- 在 NVIDIA/AMD GPU 或 Apple silicon 上运行 Qwen/Gemma 等聊天与决策模型
- 用 flide verify 校验自有模型的精确分叉行为

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L21: Flide is fast inference infrastructure for Jev-style decision models. With exact state forking it is up to 9.5 time
> L65: Flide runs on an NVIDIA GPU under Linux or Windows WSL2, on an AMD Instinct GPU under Linux, and on a Mac with Appl
> L87: ## Models

## 星数曲线

```mermaid
xychart-beta
    title "OmniJev/Flide 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 572 --> 640
    line [577, 582, 583, 584, 589, 592, 593, 595, 596, 602, 610, 612, 614, 617, 618, 620, 621, 622, 624, 627, 629, 632, 635]
```

2026-11-27 577 → 2026-12-26 635（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `269e023a3813` · [字段定义](../../DATASET.md)*
