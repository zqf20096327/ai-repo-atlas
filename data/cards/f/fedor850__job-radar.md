# fedor850/job-radar

⭐ 3 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/fedor850/job-radar) · 个人维护

**求职者的实时职位雷达：抓取+Claude 评分+Telegram 推送**

面向个人求职者的自动化助手：每 4-6 分钟轮询 LinkedIn、Indeed、招聘聚合站及约 200 个公司招聘站，去重后由 Claude（Haiku）对照用户 profile.md 逐条打分 0-100 并给出适配理由与风险；隐藏职位需有原文引用佐证的硬规则。结果以 Telegram 卡片推送并支持一键操作，配套 Google Sheet 申请追踪、Gmail 回信识别、跟进邮件草拟与 JSON 驱动的一页 CV/求职信生成器（DOCX+PDF）。部署目标为约 €5/月 的 Linux 服务器（systemd+watchdog+每日备份），内置来源与语言规则默认针对维也纳/奥地利，其他城市需按 docs/adapting.md 调整。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude (Haiku) 对每条职位 0-100 评分并解释理由、风险与缺失信息
- 隐藏判定须附广告原文引用，由代码校验，未证实猜测不静默丢弃
- Telegram 卡片一键操作，bot 从用户标记的原因中学习
- Google Sheet 追踪 + Gmail 回信识别 + 面试日历与跟进邮件草拟

## 适用场景

- 在维也纳等城市自动筛出符合自身条件（工时/语言/资历）的新职位
- 在 Telegram 里一键投递、标记状态并追踪申请漏斗
- 为每个申请生成定制的一页 ATS 友好简历与求职信

## 场景标签

`网页抓取` `工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A personal job-search assistant that watches 200+ job sources around the clock, has Claude read every new posting 
> L22: |**Reads every ad like you would**|Claude (Haiku) scores each posting 0–100 against your profile and explains *why 

## 星数曲线

```mermaid
xychart-beta
    title "fedor850/job-radar 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `06ac377220b3` · [字段定义](../../DATASET.md)*
