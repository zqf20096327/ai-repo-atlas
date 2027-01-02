# Under-Research-Labs/SNAGLINE

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Under-Research-Labs/SNAGLINE) · [官网](https://cyrax321.github.io/SNAGLINE/) · 组织维护

**给 AI Agent 执行流做实时故障检测的监控库**

以 Python 库形式提供、零第三方依赖的 Agent 监控组件：通过适配器将任意框架的事件归一化为 StepEvent，交给 Monitor 运行确定性检测器，对循环、错误级联、延迟异常等故障模式输出 JSON 风险事件。核心检测器无网络与 LLM 调用、每步 O(1)，声明 fail-open 保证不阻塞被监控 Agent。循环、错误级联、延迟检测默认启用，语义漂移、ML 集成等高级检测器为 opt-in 需安装额外 extras。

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

- 零第三方依赖，核心只需 Python 3.10+
- 确定性检测器每步 O(1)，声明微秒级开销与 fail-open 保证
- 内置循环/错误级联/延迟异常等十余类检测器，高级项 opt-in
- 提供 raw、LangChain callback、LangGraph、HTTP sidecar 等适配器与 CLI（bench/baseline/serve）

## 适用场景

- 为长时间无人值守的 Agent 运行添加故障监测
- 在自定义 Agent 循环中检测卡死与重试风暴
- 用健康运行基线对比新运行的漂移情况

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3:  SNAGLINE: Lightweight, dependency-free real-time failure detection for AI agents.
> L80: SNAGLINE separates **detection logic** from **agent logic**. An adapter normalizes framework-specific events into a
> L147: |**Zero dependencies**|The core needs nothing but Python 3.10+ -- `dependencies = []` in `pyproject.toml`, non-neg

## 星数曲线

```mermaid
xychart-beta
    title "Under-Research-Labs/SNAGLINE 星数(近 10 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-20", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 13 --> 21
    line [14, 15, 16, 15, 16, 17, 18, 19, 20, 20]
```

2026-12-06 14 → 2027-01-02 20（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2354a96ee5f0` · [字段定义](../../DATASET.md)*
