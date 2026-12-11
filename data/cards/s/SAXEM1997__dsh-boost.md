# SAXEM1997/dsh-boost

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/SAXEM1997/dsh-boost) · 个人维护 · 中文 README

**DSH 插件：压缩工具回执历史以降低 token 消耗**

面向 DeepSeek Harness 的插件，通过两种机制缩短每次模型请求回放的历史：一是投影，把大的工具回执截断为头尾加定位符，省略的中段落盘到 spill 且仍可回读；二是替换，对计划中重复的只读调用（read/grep/glob）在确定性证据满足守卫时直接提交，省去一次模型回合。附带同源设置页，用于查看降级码、节省账与生效配置，并管理作用域、影子模式与回滚。安装要求 Node.js ≥24.9.0、DSH 0.2.2-rc.4 区间版本与 pnpm；替换仅在 POSIX 可用，v1 面向 web profile。README 明确收益为事前离线估算、非每会话保底。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 工具回执投影：截断加定位符，省略中段落盘 spill 可回读
- 确定性只读替换：满足守卫的重复 read/grep/glob 调用直接提交，不再请求模型
- 影子模式准入账本：先行记账验证后再切换生效
- 同源设置页：查看降级码与节省账，管理作用域与回滚，写 scope.json 走同一 CAS

## 适用场景

- DSH 长会话中工具回执占用大量上下文时压缩请求历史
- 跨回合重复读取相同文件导致的多余模型回合削减
- 需要在不改模型判断的前提下审计并回滚 token 优化策略

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: **降低 DeepSeek Harness 的 token 消耗** — DSH 插件
> L9: 用**工具回执投影**与**确定性只读替换**把每次模型请求回放的历史压短：大回执截断成头尾加定位符、

## 星数曲线

```mermaid
xychart-beta
    title "SAXEM1997/dsh-boost 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `1242883ddb56` · [字段定义](../../DATASET.md)*
