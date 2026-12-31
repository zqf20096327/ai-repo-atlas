# vaibhav-pyy/MindWell

⭐ 10 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/vaibhav-pyy/MindWell) · 个人维护

**面向大学生的安全优先隐私保护的 AI 心理陪伴平台**

面向大学生的全栈心理健康陪伴平台（React + Flask + MySQL + Gemini）：提供 Gemini 对话陪伴、每日签到、引导活动与奖励系统；关键安全行为由可审计的确定性代码决定而非模型——危机短语规则屏在模型之前运行，危机时输出固定人工撰写消息与支持面板，AI 只能升级风险不能降级。教师分析采用 k 匿名（少于 5 人不显示）的班级聚合，紧急支持需用户明确授权才发送消息（SMTP/Twilio）并如实报告送达状态。声明非医疗服务，无临床验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 危机短语规则屏先于模型运行，escalate-only 合并策略
- k 匿名班级聚合教师分析，低于 5 名贡献者即抑制
-  consent-scoped 紧急消息（SMTP/Twilio）与真实送达状态
- 115 项后端测试 + 25 项 ML 测试，Playwright 端到端走查

## 适用场景

- 为学生提供非评判性对话与情绪支持活动
- 在危机语言出现时提供人工撰写的固定安全响应
- 教师查看班级整体心理健康趋势而不见个体
- 学生一键联系信任联系人或求助热线

## 场景标签

`聊天机器人` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A safety-first, privacy-preserving AI companion for student mental wellbeing — with consent-scoped emergency suppo
> L5: MindWell is a full-stack web platform for college students. It combines a Gemini-powered conversational
> L40: |**Layered safety**|Deterministic phrase screen (English + romanized Hindi) runs *before* the model; crisis → fixed

## 星数曲线

```mermaid
xychart-beta
    title "vaibhav-pyy/MindWell 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `66f315898d90` · [字段定义](../../DATASET.md)*
