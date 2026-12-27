# feder-cr/Jobs_Applier_AI_Agent

⭐ 32,957 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/feder-cr/Jobs_Applier_AI_Agent) · [官网](https://aihawk.app) · 组织维护

**求职申请机器人：匹配简历职位并自动填写申请表**

AIHawk 提供 website、终端应用、MCP server 三种入口，共享同一账号：读取 PDF 简历提取联系方式与职位，检索近 30 天职位并按 1-5 分评分，随后在公司官网表单中填写答案，用户逐条审阅后手动发送；可对一批职位关闭审阅。自有 AI（ChatGPT/Claude 计划）为可选项，用于评分、简历适配与答案草拟；无 AI 时搜索与填表功能照常运行。查找与发送由外部服务 API 完成，仓库本身为 MIT 开源的终端与网站代码；前 25 份申请免费，之后按份计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- website/终端/MCP server 三入口共享账号与状态
- 读取 PDF 简历、检索 30 天内职位并 AI 评分（1-5 分）
- 在公司官网表单填写答案，提交前需用户审阅或批量授权
- 提供 aihawk CLI（--json 输出）与 Claude/ChatGPT/Codex/Cursor 的 MCP 接入命令

## 适用场景

- 按职位与地点批量检索并预填求职申请表
- 用自有 ChatGPT/Claude 计划给职位打分并生成表单答案
- 在 Cursor/Claude Code 等编程工具里通过 MCP 直接调用求职流程

## 场景标签

`浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L41: |**3. Scores**|With an AI of your own, says how well each job fits your resume, from 1 to 5. Without one, everythin
> L109: Finding jobs and applying need no AI of your own. One of yours adds three things: it scores jobs against your resu

## 星数曲线

```mermaid
xychart-beta
    title "feder-cr/Jobs_Applier_AI_Agent 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 32638 --> 32980
    line [32666, 32668, 32676, 32697, 32717, 32730, 32745, 32751, 32759, 32769, 32798, 32816, 32825, 32838, 32842, 32854, 32862, 32875, 32889, 32893, 32899, 32913, 32929, 32938, 32950, 32952, 32952]
```

2026-11-28 32,666 → 2026-12-27 32,952（+286）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bd0f1eaebd4d` · [字段定义](../../DATASET.md)*
