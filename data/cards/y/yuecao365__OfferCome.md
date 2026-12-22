# yuecao365/OfferCome

⭐ 25 · TypeScript · MIT · 推送 2026-11-16 · [GitHub](https://github.com/yuecao365/OfferCome) · [官网](https://offercome.yuecao.dev/) · 个人维护 · 中文 README

**求职者的 AI 工作台：投递跟踪、简历管理与 AI 模拟面试**

开源求职工作台，浏览器使用或自托管。核心是 AI 模拟面试：选择简历并附职位描述，AI 就项目提问并根据回答追问，面试后生成总结报告。架构上由 planner/interviewer/scorer 三个 agent 组成代码驱动工作流，含动作校验、事件溯源会话、跨会话记忆、独立评分 agent 与 42 个技能包。浏览器版数据存于本地浏览器；Boss 直聘同步、语音作答与录音导入需本地部署。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三 agent（planner/interviewer/scorer）模拟面试工作流，追问基于回答生成
- 面试后报告、能力画像与跨会话弱点跟踪
- PDF/Word/图片简历解析并用作面试素材
- 42 个按需加载的面试技能包与 InterviewBench 评测接口

## 适用场景

- 面试前针对特定岗位做带追问的模拟练习
- 集中跟踪投递进度并整理面试记录
- 多场面试横向对比，规划能力提升方向

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **An open-source AI workspace for tracking applications, managing resumes, and practising interviews. Use it in your
> L16: Mock interviews are the main focus of development. Choose a resume and add a job description, and the AI asks about

## 星数曲线

```mermaid
xychart-beta
    title "yuecao365/OfferCome 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-22"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-23 24 → 2026-12-22 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `225480d99bdc` · [字段定义](../../DATASET.md)*
