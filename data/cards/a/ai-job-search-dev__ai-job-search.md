# ai-job-search-dev/ai-job-search

⭐ 76,950 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ai-job-search-dev/ai-job-search) · 个人维护

**求职者的本地 AI 投递工作流：评估职位、定制 CV 与求职信、模拟面试**

基于 Claude Code CLI 构建的求职申请框架：/setup 读取个人资料，/scrape 搜索职位，/rank 批量打分，/apply 生成定制 CV 与求职信并经 drafter-reviewer 双 agent 审阅，/interview 生成阶段化面试准备包与模拟面试，/outcome 跟踪结果并起草跟进信。核心流程宣称语言与国家无关，职位板搜索技能放在 community-portals 由社区维护。依赖 Claude 订阅或 API 额度、Python 3.10+、Bun 与 LaTeX（lualatex/xelatex）。求职贴作为不可信输入处理，经确定性完整性检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六条核心命令（/setup、/scrape、/rank、/apply、/interview、/outcome）加十二个扩展命令
- /apply 走 drafter-reviewer 双 agent 流程并编译 LaTeX 格式的 CV 与求职信
- 职位描述先过确定性完整性检查（隐藏文本、不可见字符、隐藏链接）
- 无内置职位板 CLI，通过 community-portals 复制或 /add-portal 自建搜索技能

## 适用场景

- 为不同职位批量生成定制简历与求职信
- 面试前生成准备包并做模拟面试
- 用 /outcome 跟踪投递结果并起草跟进邮件

## 场景标签

`工作流自动化` `AI 写作` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L11:  An AI-powered job application framework built on Claude Code.
> L12:  Fork it, fill in your profile, and let Claude evaluate job postings, tailor your CV,
> L51: A structured workflow that turns Claude Code into a full-stack job application assistant. Six commands carry you fr

## 星数曲线

```mermaid
xychart-beta
    title "ai-job-search-dev/ai-job-search 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 72763 --> 77330
    line [73143, 73491, 73625, 73733, 73834, 73933, 74065, 74258, 74439, 74564, 74670, 74786, 74979, 75290, 75443, 75650, 75752, 75877, 76024, 76226, 76402, 76520, 76590, 76658, 76760, 76828, 76950]
```

2026-11-25 73,143 → 2026-12-24 76,950（+3,807）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `c77e7911faeb` · [字段定义](../../DATASET.md)*
