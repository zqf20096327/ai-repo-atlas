# xLLM-AI/xllm

⭐ 1,651 · C++ · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/xLLM-AI/xllm) · [官网](https://xllm-ai.com/) · 组织维护 · 中文 README

**面向中国 AI 加速器优化的 LLM/VLM/DiT 推理引擎**

xLLM 是一个 LLM、VLM 与 DiT 模型的推理引擎，针对中国 AI 加速器（昇腾 NPU、寒武纪 MLU、摩尔线程 GPU、海光 DCU、沐曦 MACA、天数智芯 GPU）做专门优化，面向企业级部署。采用服务层与引擎层解耦架构：服务层负责调度与可用性，引擎层负责计算；基于 Mooncake 构建混合 KV cache 管理，支持全局 KV cache 的智能卸载与预取。项目已捐赠至开放原子开源基金会，并在京东核心零售业务中运行，提供 Docker 镜像与技术报告引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 LLM、VLM、DiT 三类模型推理
- 服务层/引擎层解耦架构
- 基于 Mooncake 的全局 KV cache 卸载与预取
- 支持 6 种中国 AI 加速器硬件

## 适用场景

- 在国产算力硬件上部署大模型在线服务
- 企业级离线批量推理
- 在新模型发布当日完成部署上线

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L27: **xLLM** is an **efficient LLM inference framework**, specifically optimized for **Chinese AI accelerators**, enabl
> L35: * **Service-Engine Decoupled Architecture**: The service layer handles scheduling and availability; engine layer ha
> L40: |Hardware|Abbreviation|Example|Remark|

## 星数曲线

```mermaid
xychart-beta
    title "xLLM-AI/xllm 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1628 --> 1652
    line [1630, 1633, 1634, 1635, 1636, 1637, 1638, 1640, 1642, 1643, 1644, 1647, 1649, 1650]
```

2026-11-25 1,630 → 2026-12-24 1,650（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b3f3f786d541` · [字段定义](../../DATASET.md)*
