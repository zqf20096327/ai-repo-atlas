# Eliot5566/paper-radar

⭐ 51 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Eliot5566/paper-radar) · [官网](https://eliot5566.github.io/paper-radar/public/) · 个人维护

**为编码 agent 每日筛读 arXiv 新论文的文献雷达**

每日读取 arXiv 全量新论文（约每工作日 1,500 篇），按用户用自然语言写下的兴趣条目逐条向判定模型提问是/否，返回概率并据此筛选，输出每日网页、RSS 与周选。以 MCP server、Claude Code/Codex 技能、CLI 与 GitHub Actions 定时流程提供，另有七个公开雷达免费订阅。判定用数值判断而非生成摘要以控制成本，每次运行的决策与开销记录在 data/ 中作为审计轨迹；自身筛查基准在四个 Cochrane 综述上测得，Claude 后端的概率为自报未校准，README 提示需自行标注校准。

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

- 逐兴趣条目的数值判定（yes/no 概率）而非生成摘要，全量阅读 arXiv 约 $0.06/天
- MCP server + Claude Code/Codex 技能，agent 询问无需 API key
- 七条公开雷达提供免费每日页面、周选与 RSS
- 支持 Jev/Claude/Gemini 等多后端，附 label 与 calibrate 阈值校准命令

## 适用场景

- 让编码 agent 每天告诉我今天必读的 agent 论文
- 为系统综述批量筛选文献记录
- fork 仓库自建一条自己领域的订阅雷达
- 用 RSS 把筛选结果接进 Zotero 文献库

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **A daily paper radar for you and your coding agent.** It reads every new arXiv paper (about 1,500 a weekday), keeps
> L44: The daily workflow described below uses numeric judgement rather than generated summaries. It asks a model one yes/
> L46: Judgement instead of prose is what makes the arithmetic work. There is nothing to parse and no invented labels, and

## 星数曲线

```mermaid
xychart-beta
    title "Eliot5566/paper-radar 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 48 --> 52
    line [49, 50, 51, 51]
```

2026-12-18 49 → 2026-12-26 51（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9244b7bd622f` · [字段定义](../../DATASET.md)*
