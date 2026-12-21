# emotixco/claude-skills-founder

⭐ 1,073 · Markdown · MIT · 推送 2026-12-17 · [GitHub](https://github.com/emotixco/claude-skills-founder) · 组织维护

**给创业者用的 Claude Code 技能包：从终端生成产品与融资文档**

面向创业者的 Claude Code 技能插件，含 15 个斜杠命令，覆盖创意验证、产品简报、竞品矩阵、定价策略、MVP 范围、上市计划、落地页文案、融资准备与路演大纲等。每个技能将输出保存到项目的 founder/ 文件夹，后续技能读取先前结果复用数据。外部事实附来源链接，找不到来源时标注 Estimate 或 Not found；用户自身指标缺失时以占位符呈现。安装支持 plugin marketplace 或 git clone；Windows 不支持 clone 方式。附 examples/ 五个端到端示例与 evals/ 评测结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个斜杠命令技能，覆盖验证/增长/融资三阶段
- founder/ 文件夹持久化输出，技能间复用已存数据
- 外部事实附来源链接，缺失数据以占位符标注而非编造
- 提供 examples/ 五个未编辑的完整运行示例与 evals/ 评测

## 适用场景

- 用 /validate-idea 对创业点子做七维评分与 build/pivot/kill 判定
- 生成竞品对比表并寻找定位空白
- 准备种子轮路演材料与投资人触达计划
- 按周计划制定产品上市与增长策略

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L19: > Most Claude Code skill packs are developer tools: code review, git workflows, security audits. **This one is for 
> L31: |`/validate-idea`|Stress-test with 7-dimension scorecard|
> L57: Every skill takes plain-language input and returns scorecards, tables, and checklists you can act on.

## 星数曲线

```mermaid
xychart-beta
    title "emotixco/claude-skills-founder 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 881 --> 1090
    line [898, 913, 919, 929, 934, 943, 950, 954, 965, 970, 975, 983, 987, 992, 998, 1007, 1015, 1023, 1030, 1036, 1057, 1061, 1067, 1070, 1073, 1073]
```

2026-11-22 898 → 2026-12-21 1,073（+175）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d485305cdaea` · [字段定义](../../DATASET.md)*
