# pqthangv/AutoInternshipClaude

⭐ 427 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/pqthangv/AutoInternshipClaude) · 个人维护

**用 Claude 技能自动寻找、定制简历并投递实习申请**

由两个 Claude 技能（internship-application、internship-tracker）与一个 Chrome 扩展组成的实习申请流水线：从公开列表查找职位、按职位定制一页简历（Overleaf 或 Word）、撰写求职信、自动填写申请表并记录到 tracker.xlsx。六步流程中查找/筛选由 Python 运行，定制/填写/记录由 Claude 完成，用户可逐个审阅后提交，也可授权自动提交。需付费 Claude 计划、Claude 桌面应用与 Chrome；ChatGPT 路径为 beta。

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

- 为每个职位定制一页简历并事实核查，支持 Overleaf 与 Word
- Chrome 扩展无需 Claude 即时填表，Claude 补齐其余字段
- tracker.xlsx 跟踪申请状态、跟进与面试准备
- 支持 Claude Code 命令行与 ChatGPT（beta）两种替代运行方式

## 适用场景

- 批量定制简历并自动填写实习申请表
- 用表格跟踪各申请的状态、跟进与面试准备
- 从职位链接列表批量发起申请

## 场景标签

`浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: Two Claude skills and a Chrome extension that find postings, tailor a one-page resume to each one, fill the form and
> L22: - A paid Claude plan (Pro or higher). Skills, Cowork and Claude in Chrome all need one. ChatGPT works too, in beta 

## 星数曲线

```mermaid
xychart-beta
    title "pqthangv/AutoInternshipClaude 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 410 --> 424
    line [411, 423]
```

2026-12-17 411 → 2026-12-18 423（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `2a17035b854d` · [字段定义](../../DATASET.md)*
