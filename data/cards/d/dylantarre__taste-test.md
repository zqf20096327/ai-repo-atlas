# dylantarre/taste-test

⭐ 34 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/dylantarre/taste-test) · [官网](https://dylantarre.github.io/taste-test/) · 个人维护

**为编码 agent 汇集并试跑设计技能库的工具**

汇集 165 个来自 Anthropic、OpenAI、Google、Vercel、个人作者等来源的设计技能，按网站、动效、图表、品牌、插画、终端等用途分类，每个技能经阅读评分并锁定上游提交。使用时用户向 agent 描述设计需求，路由器挑选匹配技能，在各自子代理中并行生成设计并附带无技能对照组，以盲选画廊呈现供用户挑选。每次 12 个方案的运行约消耗 1.1–1.8 百万 token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收录 165 个经评分与安全审查的设计技能，来自 160 个仓库
- 路由器按任务类型分配技能并避免同作者技能重叠
- 盲选模式隐藏技能名称，附无技能对照组
- 每个技能在独立子代理中按 Claude/GPT/Gemini 模型运行

## 适用场景

- 为落地页、仪表盘等需求同时比较多个设计技能的产出
- 在无人为偏好干扰下盲选设计方案
- 为编码 agent 按用途检索并安装设计技能

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: Design skills from Anthropic, OpenAI, Google, Vercel, HeyGen, GreenSock, Remotion, and LottieFiles sit next to ones 
> L41: - **Each skill on its own model.** Every pick runs in its own subagent on the newest Claude, GPT, or Gemini model, 
> L175: 2. **Route.** The router scores which jobs the brief is, whether it changes something that exists, and how bold it

## 星数曲线

```mermaid
xychart-beta
    title "dylantarre/taste-test 星数(近 7 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 16 --> 35
    line [17, 18, 26, 27, 31, 34, 34]
```

2026-12-24 17 → 2027-01-02 34（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `8711aab01a33` · [字段定义](../../DATASET.md)*
