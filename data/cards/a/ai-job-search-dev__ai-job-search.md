# ai-job-search-dev/ai-job-search

⭐ 76,024 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ai-job-search-dev/ai-job-search) · 个人维护

**基于 Claude Code 的本地求职申请框架：生成定制简历与求职信**

运行在用户本机的求职申请工作流框架，构建于 Claude Code CLI 之上。13 个斜杠命令覆盖建档、职位抓取、批量评分、定制简历与求职信生成（含起草-审稿双 agent 流程）、面试准备、结果追踪、Gmail/Notion 同步与离线看板。职位描述先经确定性完整性门检查（隐藏文本、注入指令），agent 只读抓取。依赖 Claude 订阅或 API 额度、Python 3.10+、Bun 与 LaTeX。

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

- /setup /scrape /rank /apply /interview /outcome 等 13 个命令的完整求职工作流
- 起草-审稿双 agent 管线生成定制 CV 与求职信，LaTeX 编译（lualatex/xelatex）
- 职位描述确定性完整性门（检测隐藏文本与注入指令）
- 工作流语言与国家无关，社区门户目录可按市场扩展

## 适用场景

- 从职位描述自动生成贴合岗位的简历和求职信
- 批量抓取职位并按匹配度生成候选清单
- 面试前生成阶段性准备材料并进行模拟面试
- 追踪各申请结果并自动起草跟进消息

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L11:  An AI-powered job application framework built on Claude Code.
> L49: A structured workflow that turns Claude Code into a full-stack job application assistant. Six commands carry you fr
> L147: This runs the full workflow: evaluate fit, draft CV + cover letter, review with a second agent, revise, and presen

## 星数曲线

```mermaid
xychart-beta
    title "ai-job-search-dev/ai-job-search 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 71697 --> 76417
    line [72090, 72279, 72434, 72568, 72815, 72923, 73027, 73143, 73491, 73625, 73733, 73834, 73933, 74065, 74258, 74439, 74564, 74670, 74786, 74979, 75290, 75443, 75650, 75752, 75877, 76024]
```

2026-11-17 72,090 → 2026-12-16 76,024（+3,934）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `2b4bb1eae5b4` · [字段定义](../../DATASET.md)*
