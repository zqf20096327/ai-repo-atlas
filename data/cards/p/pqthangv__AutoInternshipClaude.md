# pqthangv/AutoInternshipClaude

⭐ 445 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/pqthangv/AutoInternshipClaude) · 个人维护

**给求职学生：用 Claude/ChatGPT 技能自动找实习、定制简历并填表跟踪**

由两个 Claude 技能（internship-application、internship-tracker）和一个 Chrome 扩展组成的求职自动化工具集：技能用 Python 完成职位查找与筛选，由 Claude 定制一页简历并生成求职信，Chrome 扩展即时填充常规表单字段，Claude 完成其余填写；tracker 技能维护 tracker.xlsx 记录申请状态。需要付费 Claude 计划、Claude 桌面应用与 Chrome；ChatGPT 路径为 beta。支持 Claude Code 命令行部署。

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

- 两个 Claude 技能：申请定制（简历/求职信/填表/记录）与申请跟踪（tracker.xlsx）
- Chrome 扩展离线填充常规字段，无需调用 Claude
- 六步流程：查找/筛选在 Python 运行，定制/填写/记录在 Claude 运行
- 支持 Claude Code 部署与 ChatGPT beta 路径

## 适用场景

- 为多个实习岗位批量生成每岗一份的定制简历
- 自动填写申请表并逐条记录申请状态与后续跟进
- 让 Claude 自动提交申请或保留人工审核后再提交

## 场景标签

`AI 写作` `浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: Two Claude skills and a Chrome extension that find postings, tailor a one-page resume to each one, fill the form and
> L18:  Six steps: 1 Find and 2 Pick and screen run in Python; 3 Tailor runs in Claude; 4 Fill is the extension plus Claud
> L22: - A paid Claude plan (Pro or higher). Skills, Cowork and Claude in Chrome all need one. ChatGPT works too, in beta 

## 星数曲线

```mermaid
xychart-beta
    title "pqthangv/AutoInternshipClaude 星数(近 7 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 408 --> 448
    line [411, 423, 427, 431, 435, 442, 445]
```

2026-12-17 411 → 2026-12-23 445（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d6cc00a5a0fe` · [字段定义](../../DATASET.md)*
