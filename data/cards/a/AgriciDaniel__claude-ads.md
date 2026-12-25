# AgriciDaniel/claude-ads

⭐ 12,010 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/AgriciDaniel/claude-ads) · [官网](skool.com/ai-marketing-hub-pro) · 个人维护

**面向广告投放团队的 Claude Code 付费媒体审计技能插件**

以 Claude Code 插件/Agent Skill 形式分发的付费媒体运营工具，覆盖 12 个广告平台（Google、Meta 为 Tier-1，含 17 项打分控制项），其余平台提供结构化审计或通用 CSV 诊断。核心机制：先运行确定性 Python 诊断再由 LLM 综合陈述，每项检查输出 pass/fail/unknown/not_applicable 四种结果并附证据；默认只读，改动需显式批准。提供 CLI 完整安装与 claude.ai 纯 Markdown ZIP 两种运行层级，报告可渲染为 Markdown/HTML/PDF。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性 Python 诊断先于 LLM 陈述，输出带证据的 pass/fail/unknown 结果
- Google/Meta 17 项 source-grounded 控制项打分，≥60% 证据覆盖门槛
- 默认只读，改动以草稿形式给出，不直接变更广告账户
- 支持 Claude Code、Codex、Cursor、Windsurf、Gemini 等多宿主安装

## 适用场景

- 对 Google/Meta 广告账户 CSV 导出做浪费与预算诊断审计
- 计算 MER、nCAC、盈亏平衡 ROAS 等投放数学指标
- 生成活动概念、文案与创意简报
- 为代理机构/客户批量产出带证据的审计报告

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: Paid Ads (formerly Claude Ads) is a free, open source paid-media operations plugin for Claude Code, Codex, `claude.a
> L38: 3. Run `/paid-ads:ads audit google` (or `/paid-ads:ads audit meta` / `/paid-ads:ads audit all`). Deterministic Pyth
> L60: |**Tier 1 (Active Scoring & Full Diagnostics)**|Google Ads, Meta Ads|Forgiving UI-CSV and GAQL ingestion (`AccountS

## 星数曲线

```mermaid
xychart-beta
    title "AgriciDaniel/claude-ads 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 11266 --> 12077
    line [11333, 11367, 11393, 11404, 11425, 11455, 11489, 11508, 11540, 11561, 11588, 11620, 11672, 11696, 11723, 11738, 11759, 11792, 11809, 11859, 11884, 11902, 11926, 11942, 11967, 11985, 12010]
```

2026-11-26 11,333 → 2026-12-25 12,010（+677）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `f3dabe8a3404` · [字段定义](../../DATASET.md)*
