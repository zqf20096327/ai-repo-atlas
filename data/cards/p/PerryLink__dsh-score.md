# PerryLink/dsh-score

⭐ 18 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-score) · [官网](https://www.npmjs.com/package/dsh-score) · 组织维护 · 中文 README

**给 DeepSeek Harness 插件打五维带证据质量评分卡的工具**

面向 DeepSeek Harness 的本地五维质量评分器插件：输入任意 GitHub 仓库或 npm 包名，通过只读 gh api、npm view 与可选 test_drive 域采集证据，按安装成功率、维护、文档、安全、合规五个维度加权计分，输出带时间戳与来源链接的结构化评分卡或 JSON+Markdown 排行榜。缺失证据的维度如实记 no-evidence 并剔除加权分母，不估算填空；只读采证、不执行被评目标代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五维加权评分（安装25/维护20/文档20/安全20/合规15，权重可自定义）
- 每条证据记录 source、脱敏 detail 与 observedAt，可追溯
- 批量评分任务产出 JSON 与 Markdown 排行榜快照
- 可生成 shields.io 徽章与五维 JSON 信封

## 适用场景

- 在采用开源插件前核验其质量与维护状态
- 批量给仓库/npm 包生成可追溯的评分排行榜
- 为项目 README 生成质量评分徽章

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L21: `dsh-score` 是面向 DeepSeek Harness 的本地五维质量评分器：输入任意 GitHub 仓库或 npm 包名，仅通过只读 `gh api`、`npm view` 与可选 `test_drive` 域采证，输
> L25: 1. 在 DeepSeek Harness 中安装 `dsh-score`：

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-score 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-21", "2026-12-28", "2026-12-29"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-30 16 → 2026-12-29 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b00689d979be` · [字段定义](../../DATASET.md)*
