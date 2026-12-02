# xLLM-AI/xllm

⭐ 1,636 · C++ · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/xLLM-AI/xllm) · [官网](https://xllm-ai.com/) · 组织维护 · 中文 README

**面向中国 AI 加速器的 LLM/VLM/DiT 推理引擎**

xLLM 是一个推理框架，针对中国 AI 加速器（昇腾 NPU、寒武纪 MLU、摩尔线程 GPU、海光 DCU、沐曦 MACA、天数智芯 GPU）做了专门优化，面向企业级部署场景。采用服务层与引擎层解耦架构：服务层负责调度与可用性，引擎层负责计算。基于 Mooncake 构建混合 KV cache 管理，支持全局 KV cache 智能卸载与预取。项目已捐赠至开放原子开源基金会，并在京东核心零售业务中规模化运行，另有 arXiv 技术报告。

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

- 针对 6 类中国 AI 加速器专门优化
- 服务-引擎解耦架构：调度与计算分层
- 基于 Mooncake 的混合 KV cache 管理与智能卸载/预取
- 多款主流模型 day-0 支持（GLM、DeepSeek、MiniMax 系列）

## 适用场景

- 在昇腾/寒武纪等国产加速器上部署大模型推理服务
- 企业级在线推理与离线推理场景
- 需要全局 KV cache 管理的长上下文推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L26: **xLLM** is an **efficient LLM inference framework**, specifically optimized for **Chinese AI accelerators**, enabl
> L34: * **Service-Engine Decoupled Architecture**: The service layer handles scheduling and availability; engine layer ha
> L33: * **Mainstream Hardware Support**: Purpose-built and deeply optimized for Chinese AI accelerators.

## 星数曲线

```mermaid
xychart-beta
    title "xLLM-AI/xllm 星数(近 17 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02"]
    y-axis "stars" 1601 --> 1639
    line [1611, 1613, 1614, 1604, 1618, 1619, 1622, 1623, 1624, 1625, 1626, 1628, 1630, 1633, 1634, 1635, 1636]
```

2026-10-30 1,611 → 2026-12-02 1,636（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `6736dc0a430f` · [字段定义](../../DATASET.md)*
