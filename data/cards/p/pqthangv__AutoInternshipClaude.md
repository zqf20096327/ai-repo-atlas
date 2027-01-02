# pqthangv/AutoInternshipClaude

⭐ 483 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/pqthangv/AutoInternshipClaude) · 个人维护

**帮求职者的 Claude/ChatGPT 技能：找实习、定制简历、自动填表并跟踪**

由两个 Claude skills（internship-application、internship-tracker）和一个 Chrome 扩展组成：六步流程中，查找与筛选在 Python 中运行，简历定制、填表与记录在 Claude 中完成，扩展即时填充固定字段并记录录入内容，tracker 维护 tracker.xlsx 的状态与跟进。运行需要付费 Claude 计划、桌面应用与 Chrome；也支持 ChatGPT（beta）与 Claude Code 命令行方式。用户负责审核与提交，或授权 Claude 全自动提交。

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

- 两个可上传的 Claude skills：简历定制/事实核查 + 申请状态跟踪（tracker.xlsx）
- Chrome 扩展不调用 Claude 即可填充固定字段（姓名、联系方式、下拉、是非题）
- 支持 ChatGPT（beta）与 Claude Code 两种替代运行方式
- tailor 阶段支持 Overleaf（Tectonic 编译）或 Word 简历

## 适用场景

- 批量向实习职位投递并逐份定制简历与附信
- 自动填写申请表单并保留逐项录入记录
- 集中跟踪各申请的状态、跟进与面试准备

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: Two Claude skills and a Chrome extension that find postings, tailor a one-page resume to each one, fill the form and
> L18:  Six steps: 1 Find and 2 Pick and screen run in Python; 3 Tailor runs in Claude; 4 Fill is the extension plus Claud
> L22: - A paid Claude plan (Pro or higher). Skills, Cowork and Claude in Chrome all need one. ChatGPT works too, in beta 

## 星数曲线

```mermaid
xychart-beta
    title "pqthangv/AutoInternshipClaude 星数(近 15 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 405 --> 486
    line [411, 423, 427, 431, 435, 442, 445, 451, 455, 457, 461, 470, 475, 480, 480]
```

2026-12-17 411 → 2027-01-02 480（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `32ac4c792905` · [字段定义](../../DATASET.md)*
