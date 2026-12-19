# sernote/drylay

⭐ 29 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/sernote/drylay) · [官网](https://drylay.tech/) · 个人维护

**为 Agent 仿真 LLM 流量、延迟、容量与成本的模型工具**

drylay 将 LLM 平台建模为 JSON 图，配合流量轨迹做离散事件仿真：可对比两种路由策略、模拟副本下线、搜索满足延迟 SLO 的最小副本池，并输出缓存命中、p95 首字延迟与成本等指标。提供 CLI 与浏览器两种界面，同一场景可交互查看队列并编辑模型；支持用 GuideLLM/vLLM/Prometheus 实测数据校准，校准后的场景标记为 validated 需各指标误差在 15% 内。通过 npm 分发，可将技能安装到编码 Agent 中由其驱动容量查询。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离散事件仿真 LLM 流量与路由策略对比
- 按 p95 TTFT 与成功率约束搜索最小副本池
- 支持 GuideLLM 校准与 vLLM/Prometheus 指标回测
- CLI 与浏览器界面共用同一场景 JSON

## 适用场景

- 评估推理平台扩容到双倍流量所需副本数
- 分析 prompt 前缀对缓存命中与 TTFT 的影响
- 模拟副本下线时路由策略的表现
- 用线上实测数据校准容量模型后再做规划

## 场景标签

 · 领域:LLM 基础设施/容量规划

## 证据(README 行号)

> L3: drylay is an **infrastructure model for agents**. Give a coding agent a JSON diagram of your LLM platform and a traf
> L41: node cli.js capacity platform.json --find nodes --pool "@llm" --traffic 2 --slo "ttft95<=1.5,okShare>=99.5" --node-

## 星数曲线

```mermaid
xychart-beta
    title "sernote/drylay 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 4 --> 31
    line [6, 17, 24, 25, 26, 27, 28, 29]
```

2026-12-04 6 → 2026-12-19 29（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `48427c347460` · [字段定义](../../DATASET.md)*
