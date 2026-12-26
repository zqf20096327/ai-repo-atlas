# SnowSky1/restaurant-report-agent

⭐ 91 · Python · 推送 2026-12-23 · [GitHub](https://github.com/SnowSky1/restaurant-report-agent) · [官网](https://snowsky1.github.io/open-source/#restaurant) · 个人维护 · 中文 README

**面向餐饮开店者的候选选址与经营情景分析工作台**

对 2–5 个餐饮候选点做同口径比较，也可只分析一家门店；报告包含周边样本、数据来源、保本单量与三种定价策略的模拟结果，并给出证据等级 A–D 与排名敏感性。后端 LangGraph 并行采集竞品、交通、天气与生活设施，FastAPI 提供分析/比较接口，Next.js 前端提供工作台。数据源分 mock/auto/real 三档，--demo 模式无需密钥与 Node.js；模型（qwen/openai/deepseek 等）只补充文字解释，分数与排名由规则代码计算。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2–5 个候选点同口径比较，输出保本单量与三种定价策略情景
- 证据等级 A–D 与权重敏感性（首位稳定性）评估
- mock/auto/real 三种数据模式，--demo 离线样例无需密钥
- 可选 LLM 文字解释（qwen/openai/deepseek/siliconflow），规则分数由代码计算

## 适用场景

- 开店前比较多处候选点位并查看评分依据
- 用门店真实 POS、租金、人工数据校准情景模拟
- 课堂或测试中用模拟数据演示选址分析方法

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: 用同一套经营假设比较 **2–5 个餐饮候选点**，也可以只分析一家门店。报告列出周边样本、数据来源、保本单量与三种定价策略。数据不足或三个情景均不可行时，你会看到缺少哪些证据、还需要核实什么。
> L98: LangGraph 先解析位置，并行采集竞品、交通、天气和生活设施。深度分析可补充竞争与价格解释。营收模型借鉴 CompeteAI 的多轮竞争思路，分别计算价格渗透、均衡经营和品质溢价情景。
> L93: - 可选的模型解释支持 `qwen`、`openai`、`deepseek`、`siliconflow`。模型只补充文字，规则分数、样本和排名由代码计算。若要使用本机 Claude 配置的 Krill 备用服务，需主动设置 `EN

## 星数曲线

```mermaid
xychart-beta
    title "SnowSky1/restaurant-report-agent 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 89 --> 92
    line [90, 91, 91]
```

2026-12-24 90 → 2026-12-26 91（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `22dc73672609` · [字段定义](../../DATASET.md)*
