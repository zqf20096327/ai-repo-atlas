# adkit/ads-skills

⭐ 61 · MIT · 推送 2026-11-28 · [GitHub](https://github.com/adkit/ads-skills) · [官网](https://adkit.so) · 个人维护

**教 AI 代理投放广告的 Claude 技能包**

一组面向广告投放的 agent 技能：8 个平台技能（Meta/Google/TikTok/LinkedIn/Microsoft/Reddit/X/Pinterest）与 2 个策略技能，覆盖广告系列结构、受众定向、创意策略、预算管理与效果诊断。通过 npx 安装后，技能把平台规则与框架载入 agent，减少设置幻觉；可选连接 AdKit MCP 以直接创建并发布广告系列。两个策略技能采用专有许可，不可再分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个平台技能统一经 AdKit MCP 连接器（mcp.adkit.so）接入
- 2 个端到端策略技能覆盖广告系列全生命周期
- 内置 brief 工作流：产品、受众、市场与 KPI 输入
- 兼容 Claude Code、Cursor、Copilot、Windsurf、OpenAI Codex 等支持 skills 的 agent

## 适用场景

- 让 AI 代理按平台框架规划 Meta/Google 广告系列
- 为广告代理准备预算、定向与创意的结构化 brief
- 连接 AdKit 后由代理直接创建并发布广告系列

## 场景标签

 · 领域:数字营销/AI 代理技能

## 证据(README 行号)

> L3: These skills teach your agent how to run ads. They cover advertising strategy for both Meta and Google (and soon Lin
> L53: Each covers a single platform end-to-end: campaign structure, audience targeting, creative strategy, budget managem

## 星数曲线

```mermaid
xychart-beta
    title "adkit/ads-skills 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 43 --> 62
    line [44, 47, 49, 51, 52, 54, 55, 56, 57, 58, 59, 60, 61]
```

2026-12-02 44 → 2027-01-01 61（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `95e1fc423467` · [字段定义](../../DATASET.md)*
