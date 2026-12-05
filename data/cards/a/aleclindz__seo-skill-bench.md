# aleclindz/seo-skill-bench

⭐ 43 · TypeScript · MIT · 推送 2026-11-24 · [GitHub](https://github.com/aleclindz/seo-skill-bench) · [官网](https://seoagent.com/seo-skill-benchmark) · 组织维护

**对 Claude Code SEO 技能做真实运行评测的开放基准**

用带植入缺陷答案键的 fixture 网站，让参赛技能在真实 headless agent 会话（claude -p）中运行，再按预注册评分表打分：缺陷检测与陷阱规避为确定性计分，策略质量部分由匿名盲评的 LLM 评委组评分，另测量技能的 token 上下文占用。无 npm 依赖、仅需 Node ≥ 20 与 claude CLI。维护者 SEOAgent 自己的技能也是参赛者，README 声明了利益冲突并给出结构性缓解措施。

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

- 植入缺陷答案键使多数计分为确定性，陷阱命中即幻觉事件客观计分
- 预注册评分表（RUBRIC.md，按版本冻结），跨版本结果不可比
- 测量每技能的驻留 token / 激活 token 等上下文占用并纳入榜单
- harness 开放无依赖，任何人可复跑或经 PR 提交技能

## 适用场景

- 提交自己的 Claude Code SEO 技能获取公开实测分数
- 复现榜单结果或审计计分模式
- 比较各技能安装后的上下文 token 开销

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: An open benchmark for comparing **SEO skills for Claude Code** (and other coding agents).
> L44: **seo-skill-bench scores skills by running them for real against fixture sites with
> L87: |Judgment|25%|Blind LLM judge panel (3 lenses, anonymized entrants, anchored 0–10) on pre-registered questions — `h

## 星数曲线

```mermaid
xychart-beta
    title "aleclindz/seo-skill-bench 星数(近 3 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-12-05"]
    y-axis "stars" 42 --> 49
    line [48, 43, 43]
```

2026-11-02 48 → 2026-12-05 43（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `1280fca2f047` · [字段定义](../../DATASET.md)*
