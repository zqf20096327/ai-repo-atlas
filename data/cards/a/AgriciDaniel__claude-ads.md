# AgriciDaniel/claude-ads

⭐ 11,588 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/AgriciDaniel/claude-ads) · [官网](skool.com/ai-marketing-hub-pro) · 个人维护

**广告投放团队的付费媒体审计 Claude 技能：诊断浪费与预算问题**

面向代理机构、顾问与企业营销团队的付费媒体运营插件/技能，覆盖 Google、Meta 等 12 个广告平台。读取广告账户 CSV 导出或 API 数据，运行确定性的浪费、预算与 MER 诊断，按来源核查的对照清单对 Google/Meta 账户评分，输出带证据覆盖率的版本化 JSON/Markdown/HTML/PDF 报告。默认只读，变更需显式批准并带 diff 预览与回滚检查；Google/Meta 为完整诊断层，其余平台为结构化审计或建议层。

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

- 12 个广告平台的审计技能，各平台有独立控制参考与能力清单
- 确定性 Python 诊断先于文本生成，每项检查输出 pass/fail/unknown/not_applicable
- Google/Meta 17 个来源核查控制项，>=60% 证据覆盖率门槛
- 默认只读，变更草稿不改动账户，支持 SHA256 校验的发布包

## 适用场景

- 审计 Google/Meta 广告账户的浪费花费与预算节奏问题
- 计算 MER、nCAC、盈亏平衡 ROAS 等投放数学指标
- 用 CSV 导出生成带证据的审计报告（Markdown/HTML/PDF）
- 为 Claude Code、Codex、claude.ai 等宿主安装统一技能

## 场景标签

 · 领域:营销/广告投放自动化

## 证据(README 行号)

> L5: Paid Ads (formerly Claude Ads) is a free, open source paid-media operations plugin for Claude Code, Codex, `claude.a
> L38: 3. Run `/paid-ads:ads audit google` (or `/paid-ads:ads audit meta` / `/paid-ads:ads audit all`). Deterministic Pyth

## 星数曲线

```mermaid
xychart-beta
    title "AgriciDaniel/claude-ads 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 10253 --> 11709
    line [10374, 10837, 10918, 10955, 10990, 11012, 11023, 11053, 11093, 11114, 11137, 11160, 11190, 11210, 11236, 11278, 11333, 11367, 11393, 11404, 11425, 11455, 11489, 11508, 11540, 11561, 11588]
```

2026-11-07 10,374 → 2026-12-07 11,588（+1,214）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `7fd0d58669d3` · [字段定义](../../DATASET.md)*
