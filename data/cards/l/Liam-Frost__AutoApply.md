# Liam-Frost/AutoApply

⭐ 77 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Liam-Frost/AutoApply) · 个人维护 · 中文 README

**求职者本地运行的 AI 投递 Agent：找职位、打分、填表、追踪**

运行在用户自己电脑上的求职申请 Agent：读取指定雇主招聘页（支持 Greenhouse/Lever/Ashby/SmartRecruiters/Workday 等平台，46 家雇主与 16 个职位板），用可编辑的自然语言规则打分过滤，再由 AI agent 打开雇主网站完成登录注册、按简历与档案填写表单、上传材料；无法回答的问题向用户询问，提交方式由用户逐条审批或授权自动。同时只读邮箱追踪回执、维护日历、生成面试准备页，并记录每次模型调用的 token 与费用。无屏幕环境可经 Docker/systemd 服务运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI agent 逐步操作雇主网站完成申请，缺答内容询问用户而非猜测
- 自然语言打分规则先过滤职位，节省 AI 消耗
- 邮箱只读追踪回执/拒信/面试邀请并更新申请状态
- 每次模型请求记录 token、费用与单次申请成本

## 适用场景

- 让 AI 替我批量跟进目标雇主的招聘页并代填申请表
- 统一追踪投递进度、面试日程与邮箱里的回执
- 为每场面试生成带来源核对的准备页并练习问答

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  It finds postings, scores them against your own rules, and an AI agent works each application
> L24: |**Applies**|For a posting worth it, one AI agent opens the employer's site and works the application the way a car
> L99: 2. Connect an AI service when you need it. Add your résumé and check any profile draft against it. A cover letter i

## 星数曲线

```mermaid
xychart-beta
    title "Liam-Frost/AutoApply 星数(近 9 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 56 --> 120
    line [61, 62, 63, 114, 115, 83, 84, 77, 77]
```

2026-11-18 61 → 2026-12-17 77（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0cdabe30eb26` · [字段定义](../../DATASET.md)*
