# BackTrackCo/everjobs

⭐ 4 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/BackTrackCo/everjobs) · 组织维护

**在 Claude Code 内运行的求职 agent：找职位、写申请、经你确认投递**

以 Claude Code 插件形式分发（MIT 许可），求职者提供简历后按计划任务搜索职位、标注匹配度并说明理由、起草申请答案/求职信/联系人私信，默认经用户逐条确认后在职位原始页面填表投递（LinkedIn/Indeed 等禁止自动化的站点被排除）。检索来源默认为公开招聘板（Greenhouse/Lever/Ashby、HN、YC 等），可选付费服务 Tenjin 扩展 LinkedIn/Indeed 等来源。运行依赖 Claude Code 与 Node 20+。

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

- 每日定时搜索职位并给出 fit/possible/no 匹配判定与理由
- 四种投递模式，默认逐次确认后提交，不重复投同一职位
- 起草求职信、介绍邮件与招聘负责人 DM/引荐请求
- 可选付费 Tenjin 服务扩展 LinkedIn/Indeed/X 等检索源

## 适用场景

- 把每日职位搜索和初筛交给定时运行的 agent
- 在职位原始页面上半自动填写并提交申请表
- 批量起草给招聘负责人的联系信息与引荐请求
- 跟踪目标公司近 60 天的招聘相关活动

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: everjobs runs your job search inside Claude Code. Give it your resume once. On a schedule you choose, every day by d
> L22: - **Checks fit:** it marks each job fit, possible or no based on your resume and note, and says why.

## 星数曲线

```mermaid
xychart-beta
    title "BackTrackCo/everjobs 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-23 4 → 2026-12-25 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d07e64c325d7` · [字段定义](../../DATASET.md)*
