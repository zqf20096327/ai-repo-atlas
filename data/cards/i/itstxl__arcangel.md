# itstxl/arcangel

⭐ 84 · C++ · MIT · 推送 2026-12-22 · [GitHub](https://github.com/itstxl/arcangel) · 组织维护

**面向 Intel Arc Xe2 GPU 的本地 LLM 推理引擎与 API 服务**

在 Intel Xe2 架构 GPU（Arc B570/B580/B50/B60/B70、Lunar Lake 130V/140V）上本地运行 LLM 的推理引擎，用 SYCL C++/Level Zero 实现，按模型逐个调优内核。提供 OpenAI 兼容 API（本地 127.0.0.1:8082/v1），安装脚本自动检测显卡、下载模型、构建引擎并注册 systemd 服务，可原生或 Docker 部署；内置专家卸载到系统内存、投机解码、双卡切分等机制。支持 Inkling 2 Mini、Qwen4-35B-A3B、Mistral 5 Nano 三个模型，每个型号按显存提供量化与上下文配方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SYCL C++ 引擎，按模型调优内核，支持专家卸载与投机解码
- OpenAI 兼容本地 API，opencode 等编码 agent 可直接接入
- 一键安装脚本自动检测显卡并匹配量化/上下文配方
- 支持原生或 Docker 部署，实验性双卡模型切分

## 适用场景

- 在 Arc B580 等消费级显卡上本地跑编码模型
- 为 opencode 等编码 agent 提供本地 OpenAI 兼容 API
- Lunar Lake 笔记本上离线运行 LLM

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  An inference engine built for Intel Xe2, running on your own machine.
> L19: B580, the Arc Pro B50, B60 and B70, and the Arc 130V and 140V in Lunar Lake laptops. Discrete Battlemage cards also
> L209: has its own engine (hybrid attention, hyper-connections, experts streamed from system RAM). ArcAngel is SYCL C++ o

## 星数曲线

```mermaid
xychart-beta
    title "itstxl/arcangel 星数(近 23 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 10 --> 90
    line [16, 19, 22, 29, 34, 36, 45, 50, 55, 59, 63, 66, 71, 72, 74, 76, 77, 78, 79, 81, 82, 83, 84]
```

2026-11-29 16 → 2026-12-28 84（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0e1ecf5e85c1` · [字段定义](../../DATASET.md)*
