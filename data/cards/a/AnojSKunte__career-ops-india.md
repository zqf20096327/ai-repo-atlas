# AnojSKunte/career-ops-india

⭐ 15 · Python · MIT · 推送 2026-11-09 · [GitHub](https://github.com/AnojSKunte/career-ops-india) · 个人维护

**面向印度求职者的 AI 求职流水线：扫描、评估、定制简历**

面向印度市场早期职业求职者的命令行求职流水线。扫描器直接查询 Greenhouse/Lever/Ashby 等 ATS JSON API 及 LinkedIn、Instahyre、Naukri 等来源，结果存入 SQLite；再在 Claude Code 或 Gemini CLI 中通过斜杠命令让 AI 按 10 维度 A–F 评分岗位、改写简历生成 PDF、跟踪申请、准备面试与薪资谈判。扫描无需 AI key，评估环节需至少一个 AI CLI；个人数据均 gitignored 留在本地。预配置 230 家印度公司。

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

- 多来源岗位扫描：ATS JSON API、LinkedIn 公开 guest API、Instahyre/Cutshort/Wellfound/Naukri
- AI 按 10 维度（权重含技能匹配 25%、薪资 20% 等）给出 A–F 评分与幽灵岗位检测
- /pdf 命令按 JD 注入关键词改写简历并生成 PDF，声明保持真实
- /prep、/negotiate、/contact 覆盖面试准备与印度市场薪资谈判脚本

## 适用场景

- 系统扫描印度数据/分析/产品岗并按匹配度排序
- 针对具体 JD 生成定制简历 PDF
- 跟踪投递进度并分析转化率
- 面试前生成公司简介与 SQL/案例学习计划

## 场景标签

`AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **AI-powered job search pipeline for the Indian market**
> L23: |`python main.py scan`|**Multi-tier scan across all sources**: ATS APIs, aggregator APIs, RSS feeds, and JobSpy. Pe
> L59: Open Claude Code or Gemini CLI in this folder. The AI has already read your CV, your target salary, and your skills

## 星数曲线

```mermaid
xychart-beta
    title "AnojSKunte/career-ops-india 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8f37b90004a4` · [字段定义](../../DATASET.md)*
