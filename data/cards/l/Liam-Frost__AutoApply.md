# Liam-Frost/AutoApply

⭐ 84 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/Liam-Frost/AutoApply) · 个人维护 · 中文 README

**本地运行的求职 AI Agent：找职位、评分、代填申请并跟踪结果**

AutoApply 是运行在用户自己电脑上的求职助手：读取所选雇主（Greenhouse、Lever、Ashby、SmartRecruiters、Workday 等 46 家雇主、16 个职位板）的招聘页，按用户可编辑的自然语言规则打分；一个 AI agent 打开雇主站点逐项完成申请表（读取页面、注册登录、从简历与档案填表、上传文件），缺什么向用户提问而不臆造；提交方式由用户选定（自动/审批/交还窗口），并以只读方式收邮件跟踪结果，提供日历、面试准备页、Telegram/Discord 卡片与逐次模型调用成本记录。依赖 Claude 或 ChatGPT 订阅或 API key；不绕过 CAPTCHA 与人工验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI agent 逐步代填申请表，缺口信息向用户提问而非臆造
- 提交三种人工门控模式：自动（默认）、审批后、停在最后一步交还窗口
- 只读邮箱跟踪确认/拒信/面试邀请并更新申请状态
- 每次模型请求记录 token 与成本；单次申请默认 400 步、45 分钟预算

## 适用场景

- 让 agent 代我逐个完成目标雇主的在线申请表
- 跟踪所有申请的状态并集中管理面试日程
- 在 Linux 服务器/NAS 上长期定时跑职位扫描

## 场景标签

`AI 助手` `网页抓取` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  It finds postings, scores them against your own rules, and an AI agent works each application
> L24: |**Applies**|For a posting worth it, one AI agent opens the employer's site and works the application the way a car

## 星数曲线

```mermaid
xychart-beta
    title "Liam-Frost/AutoApply 星数(近 10 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-11"]
    y-axis "stars" 54 --> 120
    line [59, 60, 61, 62, 63, 114, 115, 83, 84, 84]
```

2026-11-12 59 → 2026-12-11 84（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e55d5b1f2003` · [字段定义](../../DATASET.md)*
