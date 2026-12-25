# OmniJev/Flide

⭐ 632 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/OmniJev/Flide) · [官网](https://flide.org) · 组织维护

**Jev 决策模型的高速推理引擎，提供 exact state forking 服务**

面向 Jev 风格决策模型的推理基础设施：通过 exact state forking 将一个状态分叉为多个问题，每问一次前向即可作答，声称比 vLLM 和 SGLang 最高快 9.5 倍，并以 `/v1/systemone` API 对外服务。支持 NVIDIA GPU（Linux/WSL2）、AMD Instinct GPU（Linux）和 Apple silicon（经 MLX），提供 uv pip 安装与 Docker 镜像，附带 `flide verify` 校验分叉正确性、FP8/int8 量化、会话缓存与张量并行等选项。以 Apache-2.0 许可发布，附 arXiv 论文引用信息。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- exact state forking：一个状态分叉为多个问题，各自一次前向作答
- 提供 `/v1/systemone` 决策推理 API，单请求最多 256 个选项
- 支持 NVIDIA/AMD Instinct GPU 与 Apple silicon（MLX）
- `--batch-invariant` 提供批量无关的确定性输出，`flide verify` 校验精确分叉

## 适用场景

- 对批量数据（如 1 万封邮件）逐条回答多个决策问题
- 为基于决策模型的 agent 会话提供低延迟推理服务
- 将 Qwen/Gemma 等聊天模型与决策模型部署为本地 API 服务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: Flide is fast inference infrastructure for Jev-style decision models. With exact state forking it is up to 9.5 time
> L64: Flide runs on an NVIDIA GPU under Linux or Windows WSL2, on an AMD Instinct GPU under Linux, and on a Mac with Appl
> L67: uv pip install flide

## 星数曲线

```mermaid
xychart-beta
    title "OmniJev/Flide 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 565 --> 638
    line [571, 577, 582, 583, 584, 589, 592, 593, 595, 596, 602, 610, 612, 614, 617, 618, 620, 621, 622, 624, 627, 629, 632]
```

2026-11-26 571 → 2026-12-25 632（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8d921908955c` · [字段定义](../../DATASET.md)*
