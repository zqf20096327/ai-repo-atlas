# NeoZi12/dispatchseo

⭐ 107 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/NeoZi12/dispatchseo) · [官网](https://dispatchseo.com) · 个人维护

**给网站主用的 SEO 自动化后端：AI 研究关键词并生成文章发到你仓库**

DispatchSEO 是一个自托管的 SEO 内容自动化后端：从 Search Console 与 Google Autocomplete 挖掘有真实搜索需求的关键词，经人工审批队列（或 auto 模式）后，由定时任务把文章/小工具构建成 GitHub 仓库的 pull request，并提供每日排名检查、Search Console 快照、索引验证与趋势雷达。系统本身只做状态、调度与审批门，内容生成由外接的编码 agent（经 MCP 的 61 个工具）完成；支持 Claude 应用自定义连接器接入，要求 WordPress 或 GitHub 仓库形态的站点，Docker 约 1GB 内存即可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP server 提供与仪表盘对等的 61 个工具（队列、关键词、排名、外链等）
- 定时任务将批准的想法构建为仓库 PR，含 SERP 校验与同质化审查
- 支持 Claude Code / Codex / Cursor 等多 agent 切换，无需改仓库
- 免费层仅用 Search Console 与 Autocomplete 数据即可运行

## 适用场景

- 给存放在 GitHub 仓库的网站（含 Lovable 站点）自动产出 SEO 文章
- 通过 Search Console 数据挖掘可取胜的关键词并排期发布
- 用 VPS 或树莓派长期运行无人值守的夜间构建任务
- 一站管理多个站点的内容发布与排名追踪

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L15:  DispatchSEO researches keywords with real search demand, writes fact-checked articles and publishes them for you, 
> L69: The backend is deliberately boring: state, scheduling, and an approval gate.
> L121: - **An AI to drive it.** Your AI is the engine, and it can be the ordinary

## 星数曲线

```mermaid
xychart-beta
    title "NeoZi12/dispatchseo 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-22", "2026-12-26", "2026-12-29"]
    y-axis "stars" 98 --> 108
    line [99, 100, 102, 103, 104, 105, 106, 107, 107]
```

2026-11-30 99 → 2026-12-29 107（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `abff5e8644c7` · [字段定义](../../DATASET.md)*
