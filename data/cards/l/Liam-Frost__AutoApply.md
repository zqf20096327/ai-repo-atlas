# Liam-Frost/AutoApply

⭐ 114 · Python · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/Liam-Frost/AutoApply) · 个人维护 · 中文 README

**本地运行的求职申请 AI Agent：找岗、评分、代填表、人工把关提交与追踪**

在用户自己电脑上运行的求职助手：读取所选雇主的招聘页（内置 46 家雇主与 16 个职位板，兼容 Greenhouse/Lever/Ashby/SmartRecruiters/Workday），按可编辑的自然语言规则评分过滤；单个 AI agent 从职位页到确认全程操作申请表单，缺答问题交还用户，不编造信息；支持只读邮件追踪结果、日历聚合、Telegram/Discord 卡片交互，并记录每次模型请求的 token 与成本。面向求职者（含实习/应届/在职不同阶段），桌面安装包与 Docker/服务器部署均提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI agent 端到端操作申请表单，未告知信息会询问而非猜测
- 提交策略可配置：自动/需批准/停在最后一步交出窗口，按公司可设
- 只读邮箱追踪确认、拒信与面试邀请，并汇入日历与提醒
- 每次模型请求记录 token、按模型与功能的成本，申请设 400 步/45 分钟预算上限

## 适用场景

- 按自己设定的规则批量筛选并代为填写目标雇主的职位申请
- 跨设备用 Telegram/Discord 卡片审批和补全申请
- 在 Linux 服务器/NAS 上长期运行求职代理并通过浏览器访问

## 场景标签

`浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  It finds postings, scores them against your own rules, and an AI agent works each application
> L24: |**Applies**|For a posting worth it, one AI agent opens the employer's site and works the application the way a car
> L77: 2. **AI service**: sign in with a Claude or ChatGPT subscription, or paste an API key (see below).

## 星数曲线

```mermaid
xychart-beta
    title "Liam-Frost/AutoApply 星数(近 10 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-26", "2026-12-02", "2026-12-03"]
    y-axis "stars" 51 --> 119
    line [56, 57, 56, 59, 60, 61, 62, 63, 114, 114]
```

2026-10-31 56 → 2026-12-03 114（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `97769cb03f5d` · [字段定义](../../DATASET.md)*
