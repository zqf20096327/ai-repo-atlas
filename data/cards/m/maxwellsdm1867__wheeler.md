# maxwellsdm1867/wheeler

⭐ 15 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/maxwellsdm1867/wheeler) · 个人维护

**科学家的科研工作流插件：在 Claude Code/Codex 中运行可溯源研究**

Wheeler 是装载于 Claude Code 与 OpenAI Codex 的研究插件（v0.17.0，Beta），含 40 个研究 act、Wheeler Voice 路由与四个 MCP 服务器。功能覆盖讨论、任务规划、执行分析、带严格引用的写作、文献摄取与知识图谱构建；每次工具调用自动生成 W3C PROV-DM 溯源链，数据或脚本变更会将下游发现标记为过期并降低稳定性分。知识图谱与工件本地运行，需 Python 3.11+、uv 与 Neo4j，不自带托管服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 40 个研究 act 跨 Claude Code 与 Codex 双宿主共用同一插件
- 一次工具调用生成 W3C PROV-DM 完整溯源链
- 变更传播：脚本/数据更新自动标记下游发现过期并降稳定性分
- 计划阶段预注册图表 mockup 并渲染可视化简报

## 适用场景

- 规划并执行带完整溯源记录的科研分析
- 从已有代码、数据、论文引导生成知识图谱
- 撰写带严格引用约束的论文草稿
- 科研小组分工协作并复核独立执行结果

## 场景标签

`科研工具` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L12: Wheeler is a thinking partner for scientists, native to Claude Code and OpenAI Codex. Both hosts load the same Whee
> L122: **Traceable results.** When Wheeler creates a finding, it automatically records what script ran, what data it cons

## 星数曲线

```mermaid
xychart-beta
    title "maxwellsdm1867/wheeler 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3149ad6fb984` · [字段定义](../../DATASET.md)*
