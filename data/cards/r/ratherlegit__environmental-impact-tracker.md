# ratherlegit/environmental-impact-tracker

⭐ 16 · Python · MIT · 推送 2026-11-18 · [GitHub](https://github.com/ratherlegit/environmental-impact-tracker) · 个人维护

**统计 Claude Code 用量并折算能耗/水耗的技能**

以 Claude Code 技能形式分发：通过 Stop 钩子在每次响应后台记录 token 数，按内置能耗模型（每查询固定开销+每 token 边际费率+长上下文低费率档）换算为瓦时与毫升水耗，并生成周/月/季/年报告、按项目分解、趋势图与可分享 HTML 卡片，附充电次数等类比。安装为复制文件到技能目录，需 Python 3，首次使用需配置模式、钩子、回填历史与 CLAUDE.md 规则。数值为基于公开文献的估算而非官方数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Stop 钩子自动记录每次响应（含 subagent），不依赖模型主动记录
- 固定开销+边际费率+长上下文分档的能耗模型，含计算示例
- 终端报告与自包含 HTML 可分享卡片，支持 --anonymize 匿名化
- 从 Claude Code 会话记录回填历史用量

## 适用场景

- 跟踪自己在 Claude Code 上的能耗与水耗
- 按项目统计 AI 使用环境影响并生成周期报告
- 导出可截图分享的环境影响卡片

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: A Claude Code skill that calculates and displays the environmental footprint of your AI interactions, translating ab
> L141: Claude Code writes the token counts for every response into its session transcripts. `scripts/impact_hook.py` runs
> L16: - **Tracks everything**: a Stop hook logs every response, subagents included, so nothing depends on Claude remember

## 星数曲线

```mermaid
xychart-beta
    title "ratherlegit/environmental-impact-tracker 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-28 16 → 2026-12-27 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `15771997a316` · [字段定义](../../DATASET.md)*
