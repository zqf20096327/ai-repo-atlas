# Under-Research-Labs/SNAGLINE

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Under-Research-Labs/SNAGLINE) · [官网](https://cyrax321.github.io/SNAGLINE/) · 组织维护

**AI agent 运行流的实时故障检测库：识别循环与错误级联**

零第三方依赖的 Python 监控库，通过适配器将任意框架的 agent 执行事件归一化为 StepEvent，交由 Monitor 运行确定性检测器：循环、错误级联、延迟异常为核心三类，另有目标漂移、token 失控、副作用重复等 opt-in 检测器。核心路径无网络与 LLM 调用，每步开销微秒级，带 fail-open 保证不影响宿主 agent。面向需要长时无人值守运行 agent 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖核心（仅 Python 3.10+），每步微秒级开销（M1 实测中位 1.53 us/step）
- 框架无关架构：raw 循环、LangChain 回调、LangGraph、HTTP sidecar 适配器
- fail-open 保证：检测器/接收器异常不会传播到宿主 agent
- 流式与离线回放两种分析模式，基线可定期重训

## 适用场景

- 长时无人值守 agent 运行中实时发现卡死循环
- 生产环境中以极低开销监控每一步 agent 执行
- 对已导出的轨迹文件做离线故障回放分析

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3:  SNAGLINE: Lightweight, dependency-free real-time failure detection for AI agents.
> L27: SNAGLINE asks a narrower question: can a zero-dependency, O(1) per-step monitor catch the most common failure modes
> L77: 1. An **adapter** (raw loop, LangChain callback, LangGraph stream wrapper, or HTTP sidecar) observes something happ

## 星数曲线

```mermaid
xychart-beta
    title "Under-Research-Labs/SNAGLINE 星数(近 8 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-20", "2026-12-26"]
    y-axis "stars" 13 --> 19
    line [14, 15, 16, 15, 16, 17, 18, 18]
```

2026-12-06 14 → 2026-12-26 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `516c0f372233` · [字段定义](../../DATASET.md)*
