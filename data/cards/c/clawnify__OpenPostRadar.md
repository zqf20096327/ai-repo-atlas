# clawnify/OpenPostRadar

⭐ 3 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/clawnify/OpenPostRadar) · [官网](https://www.clawnify.com/v1/linkedin-social-listening?utm_source=github&utm_medium=repo&utm_campaign=OpenPostRadar) · 组织维护

**为 B2B 获客检索 LinkedIn/Reddit 求助帖并起草评论的社交监听应用**

开源社交监听应用模板：Agent 按用户设定的搜索词在 LinkedIn（可选 Reddit）上寻找询问相关产品/服务的人，读帖全文并按匹配度打分，为每条结果生成入选理由、草拟评论与建议发布人选，进入待发布队列；用户自行编辑并以本人账号发布，应用本身不代发任何内容。技术栈为 React + Tailwind + Hono API + SQLite，提供 OpenAPI 接口供外部 Agent 驱动；通过链接去重、跳过原因记录与可编辑的措辞 playbook 持续调整检索口味。每日队列上限 15 条，应用本体不调用模型。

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

- Agent 检索 LinkedIn/Reddit 帖子并给出匹配分、理由与草拟评论
- 人机分工：应用只入队，评论由用户以本人账号手动发布
- 按链接去重、记录跳过原因，并根据用户编辑维护措辞 playbook
- 完整 OpenAPI 接口，可由外部 Agent 驱动；本地无调度器时用 agent.md 流程

## 适用场景

- 为 B2B 业务寻找正在询问相关方案的潜在客户帖
- 市场团队每天按计划批量获取值得回复的社交对话
- 在 Reddit 参与讨论前先核查版规并草拟合规回复

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: Your agent searches LinkedIn for people asking about what you do, skips every post you have already seen, and queues
> L57: - **It doesn't call a model.** The app stores, deduplicates and schedules. The reading, scoring and drafting are yo

## 星数曲线

```mermaid
xychart-beta
    title "clawnify/OpenPostRadar 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `d79558ee4de1` · [字段定义](../../DATASET.md)*
