# ai-job-search-dev/ai-job-search

⭐ 76,520 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ai-job-search-dev/ai-job-search) · 个人维护

**基于 Claude Code 的本地求职申请框架：评估职位、定制简历与求职信**

把 Claude Code 改造为求职申请助手的工作流框架：六个核心命令覆盖建档、抓取职位、排序、投递、面试准备与结果跟踪，另扩展 /gmail-sync、/notion-sync、/html-report 等十个命令。简历用 lualatex、求职信用 xelatex 编译，投递前通过确定性完整性检查过滤职位文本中的隐藏指令。语言与国别无关，职位板搜索技能由 community-portals 社区按市场提供。需自备 Claude Code 订阅或 API 额度。作者以自身求职经历（69 份投递、20 场初面）作为使用记录。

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

- 六个核心命令构成建档→搜索→排序→投递→面试→跟踪的完整流程
- 职位描述先经确定性完整性检查（隐藏文本/隐藏指令检测）再进入评估
-  drafter-reviewer 双 agent 管线：起草、复审、修订后输出
- 职位板搜索技能按国家/市场存放于 community-portals，可用 /add-portal 自建

## 适用场景

- 批量抓取匹配个人档案的职位并生成排序候选清单
- 针对单个职位生成定制简历与求职信并编译 PDF
- 面试前生成按阶段定制的准备包并做模拟面试
- 把申请流水线只读发布到 Notion 或生成离线仪表盘

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11:  An AI-powered job application framework built on Claude Code.
> L49: A structured workflow that turns Claude Code into a full-stack job application assistant. Six commands carry you fr
> L147: This runs the full workflow: evaluate fit, draft CV + cover letter, review with a second agent, revise, and presen

## 星数曲线

```mermaid
xychart-beta
    title "ai-job-search-dev/ai-job-search 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 72038 --> 76798
    line [72434, 72568, 72815, 72923, 73027, 73143, 73491, 73625, 73733, 73834, 73933, 74065, 74258, 74439, 74564, 74670, 74786, 74979, 75290, 75443, 75650, 75752, 75877, 76024, 76226, 76402]
```

2026-11-19 72,434 → 2026-12-18 76,402（+3,968）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `d53d521b908f` · [字段定义](../../DATASET.md)*
