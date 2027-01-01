# yyexee/pyrit

⭐ 206 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/yyexee/pyrit) · [官网](https://yyexee.github.io/pyrit/) · 组织维护

**给安全团队的生成式 AI 红队测试工具包**

面向生成式 AI 的开源红队工作台，帮助安全团队通过自动化扫描、自适应多轮攻击与人工引导测试定位模型和 AI 应用的安全薄弱点。编排器将 prompt 转换器、目标与评分器串联，使同一策略可重复运行并一致评分；CLI、SDK 与 notebook 三种入口共享同一核心。目标端可插拔，不绑定单一供应商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动化扫描与自适应多轮攻击策略
- 编排器串联 converters/targets/scorers，策略可复跑且评分一致
- CLI、SDK、notebook 三种入口共享同一核心
- targets 可插拔，不锁定单一供应商

## 适用场景

- 对模型或 AI 应用做自动化安全扫描
- 运行多轮对抗策略并统一评分复测
- 红队人工引导式测试生成式 AI 系统

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L18: PyRIT is an open-source workbench for red-teaming generative AI. It helps security teams locate safety and security
> L20: An orchestrator chains prompt converters, targets and scorers, so the same strategy can be re-run and scored consis

## 星数曲线

```mermaid
xychart-beta
    title "yyexee/pyrit 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 226
    line [11, 207, 206, 206]
```

2026-12-28 11 → 2027-01-01 206（+195）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `35da020c6faf` · [字段定义](../../DATASET.md)*
