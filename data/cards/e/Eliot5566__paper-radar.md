# Eliot5566/paper-radar

⭐ 51 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Eliot5566/paper-radar) · [官网](https://eliot5566.github.io/paper-radar/public/) · 个人维护 · 中文 README

**为研究者提供 arXiv 论文按兴趣自动筛选的每日雷达，含 MCP 服务**

每日读取 arXiv 新论文（工作日约 1,500 篇），按用户用自然语言写的兴趣条目逐篇向决策模型提问并返回概率，输出 must-read/maybe 列表、网页页面与 RSS。提供 MCP server、Codex/Claude Code 技能、Claude 插件，以及七个免安装的公开订阅雷达；支持 Cochrane 系统综述的文献筛选模式，并记录每次判定的成本与模型版本。后端可选 TypeSafe Jev、Gemini Decision 1、Claude 或 OpenRouter 模型，需 fork 仓库并配置一个 API key 才能运行自建雷达。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐篇对每条兴趣返回概率判定而非生成式摘要，成本约 $0.06/天读全部 arXiv
- 提供 MCP server 与 Codex/Claude Code 技能供编码 agent 调用
- 在 4 个未见过的 Cochrane 综述上筛选 19,447 条记录的基准数据
- 每个判定、概率与模型版本提交到 data/ 作为审计轨迹

## 适用场景

- 让编码 agent 每天告诉我今天该读哪些 arXiv 论文
- 为系统综述筛选大量导出的文献记录
- 订阅现成雷达 RSS，把筛选结果接进 Zotero

## 场景标签

`推荐系统` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **A daily paper radar for you and your coding agent.** It reads every new arXiv paper (about 1,500 a weekday), keeps
> L31: |Ask my coding agent what to read|MCP server and plugin for Codex, Claude Code and others|uv or pip; no key|
> L44: The daily workflow described below uses numeric judgement rather than generated summaries. It asks a model one yes/

## 星数曲线

```mermaid
xychart-beta
    title "Eliot5566/paper-radar 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-22", "2026-12-25", "2027-01-01"]
    y-axis "stars" 48 --> 52
    line [49, 50, 51, 51]
```

2026-12-18 49 → 2027-01-01 51（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6a3231c128fd` · [字段定义](../../DATASET.md)*
