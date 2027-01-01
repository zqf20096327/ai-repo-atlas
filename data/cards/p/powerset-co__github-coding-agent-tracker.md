# powerset-co/github-coding-agent-tracker

⭐ 14 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/powerset-co/github-coding-agent-tracker) · [官网](https://research.powerset.co/) · 组织维护

**追踪公开 GitHub 提交中 AI 编码代理占比的可审计数据集**

以公开仓库形式提供 AI 编码代理提交数量的时间序列日志：每日 GitHub Action 通过 GitHub Search API 统计带有各代理签名的公开提交，结果以 CSV 存入 data/ 目录并附图表。README 说明方法论局限：仅覆盖公开仓库、默认分支提交及留有签名（如 Co-Authored-By）的提交。支持用 DuckDB 直接查询 CSV，也可用 bun 在本地运行抓取脚本与回填历史数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日自动更新的公开提交中 AI 代理占比数据（10 日滚动平均）
- 按 10 个编码代理签名定义 GitHub Search 检索查询
- 数据以扁平 CSV 存储，可用 DuckDB 直接查询
- 提供本地单日抓取与历史回填脚本（bun + GitHub token）

## 适用场景

- 查看公开 GitHub 上各编码代理的使用占比趋势
- 下载 CSV 用 DuckDB 做自定义统计分析
- 回填历史日期数据以补全时间序列

## 场景标签

 · 领域:开发者生态/数据追踪

## 证据(README 行号)

> L3: A public, auditable log of AI coding agent commit counts on public GitHub repos over time.
> L33: A daily GitHub Action uses the GitHub Search API to count new public commits matching each coding agent's signature

## 星数曲线

```mermaid
xychart-beta
    title "powerset-co/github-coding-agent-tracker 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d287f03ac325` · [字段定义](../../DATASET.md)*
