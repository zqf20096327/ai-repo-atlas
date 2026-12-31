# DaizeDong/buy-me-a-car

⭐ 15 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/DaizeDong/buy-me-a-car) · [官网](https://daizedong.github.io/projects/) · 个人维护 · 中文 README

**面向美国购车者的 Claude Code 技能：比价、估算落地价、审报价**

一个安装在 Claude Code 中的购车技能（v1.4.1，MIT 许可），按预算与候选车型生成私密对比和中文买家报告（HTML/PDF），将标价、估算落地价（OTD）与书面报价分开标注；也支持审阅 CARFAX 报告、起草经销商回复等单项任务。数据覆盖 50 州与 DC，但经验证的税费计算档案范围较窄且会随证据过期失效；买家信息存放在独立的私有配套 Git 仓库中，联系经销商等操作需用户授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成私密对比报告与中文买家报告（HTML 与 PDF）
- 分开标注标价、估算落地价与已确认书面报价
- 买家数据仅存于私有配套 Git 仓库，敏感操作需授权
- 支持审阅 CARFAX 报告、起草经销商邮件等单项技能

## 适用场景

- 在美国买车时比较多个在售车源与经销商报价
- 估算含税费在内的落地总价
- 请 AI 审读经销商书面报价并起草回复
- 取车前按清单核对车辆与文件

## 场景标签

 · 领域:消费决策/生活工具

## 证据(README 行号)

> L5: A car-buying skill for Claude Code that helps US buyers compare listings, estimate out-the-door prices and review wr
> L15: Start with your budget and the cars you’re considering. After the first round of research, you get a private compar

## 星数曲线

```mermaid
xychart-beta
    title "DaizeDong/buy-me-a-car 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-31"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-02 13 → 2026-12-31 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0e9410b7cf78` · [字段定义](../../DATASET.md)*
