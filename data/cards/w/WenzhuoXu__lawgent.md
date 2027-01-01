# WenzhuoXu/lawgent

⭐ 28 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/WenzhuoXu/lawgent) · 个人维护 · 中文 README

**面向执业律师的多法域法律 AI agent，带引文核验**

法律研究与文书代理工具：从 23 个法域的 40 个官方数据库实时调取法律法规与判例，对每条引用回溯原文核验，输出备忘录、修订模式红线文本、工作簿或幻灯片。运行方式有两种：本仓库自带的 agent 循环（现处维护状态，Anthropic/OpenAI API key 可选）或作为法律插件运行于 Claude Code（MCP 服务器、生成技能、子代理）。默认按中国法律框架组织引用层级，支持航空法扩展包与本地语料摄取。README 明确声明输出不可作为法律意见替代，引文核验默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 个法域 40 个官方法律数据库接入，含北大法宝、国家法律法规数据库、EUR-Lex、eCFR、e-Gov
- 引文审计：回答展示前重新拉取被引文档并回溯比对引文，不通过即修复或标记
- Claude Code 作为第二运行通道：以 MCP 服务器、Claude Code 技能与子代理形式接入
- 语义检索缺失时用本地 bge 重排序器对命中结果重排

## 适用场景

- 跨多国执业时检索官方法律原文并核验引文出处
- 起草备忘录、修订红线文本、汇报幻灯片等法律文书
- 研究中国民航、FAA、EASA 等航空监管法规

## 场景标签

`科研工具` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **An open-source legal AI agent — grounded, multi-jurisdiction, citation-verified.**
> L17: > **Who it is for.** A practising lawyer — a solo practitioner, an in-house team of one, or
> L144: **2. Every claim carries a pinpoint, and pinpoints are audited, not trusted.** An answer that

## 星数曲线

```mermaid
xychart-beta
    title "WenzhuoXu/lawgent 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 18 --> 29
    line [19, 20, 21, 24, 25, 26, 27, 28, 28]
```

2026-12-02 19 → 2027-01-01 28（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `87a9383b2d9f` · [字段定义](../../DATASET.md)*
