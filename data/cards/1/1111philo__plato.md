# 1111philo/plato

⭐ 26 · JavaScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/1111philo/plato) · [官网](https://philosophers.group/plato-agentic-classroom/) · 组织维护

**给学习者提供 AI 教练对话式微学习课程的开源平台**

开源微学习平台：每节课围绕一个范例与 2-4 个学习目标，AI 教练在持续对话中创建活动、评估文本/图片提交、维护知识库并追踪掌握进度，目标 11 次交互约 20 分钟完成，超时后教练自适应降级目标而非强制截断。管理端提供 On-Target Rate 与参与度 KPI、课程/用户/课堂定制管理，支持插件扩展（脚手架命令创建），GitHub Issues 由自动化 intake agent 分类。需 AWS Bedrock 凭据才能开始课程对话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 教练单轮持续对话中完成活动创建、提交评估与进度追踪
- 按交互次数分段的微学习节奏策略（1-7/8-10/11+/20+ 阶段行为不同）
- 插件系统：一条命令脚手架生成，可添加管理页、路由与生命周期钩子
- 无障碍设计：屏幕阅读器支持与键盘导航（遵循 MITRE Chatbot Accessibility Playbook）

## 适用场景

- 让学习者通过 AI 对话完成约 20 分钟的微学习课程
- 教育机构在管理面板追踪课程完成率与学习参与度
- 通过插件扩展自定义管理页面与服务器路由

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: An Open Source, AI-powered microlearning platform. Learners work through focused, exemplar-driven lessons in a conti
> L76: **plato** runs a single model on Amazon Bedrock: **Claude Haiku 5.5**, through

## 星数曲线

```mermaid
xychart-beta
    title "1111philo/plato 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-26"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-27 25 → 2026-12-26 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `edbfbf42348e` · [字段定义](../../DATASET.md)*
