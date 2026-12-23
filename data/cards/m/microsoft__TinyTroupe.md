# microsoft/TinyTroupe

⭐ 7,787 · Jupyter Notebook · MIT · 推送 2026-12-16 · [GitHub](https://github.com/microsoft/TinyTroupe) · 组织维护

**面向研究者与业务人员的 LLM 多智能体人格模拟库**

实验性 Python 库，用 LLM 驱动具有特定人格、兴趣与目标的模拟人物（TinyPerson），在模拟环境（TinyWorld）中相互倾听、回应并展开生活，用于理解人类行为而非直接支持行为。默认模型为 GPT-6 Luna，一轮行动包含提议与抽样实现两次模型调用；提供行为验证（persona_adherence、self_consistency 等 Proposition）、实证统计检验、成本跟踪、缓存与并行模拟。README 明确标注处于早期阶段、API 频繁变动，仅限研究与模拟用途并附法律免责声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 可定制人格的 TinyPerson 与 TinyWorld 模拟环境
- persona_adherence、self_consistency 等 Proposition 行为监控机制
- SimulationExperimentEmpiricalValidator 用 t-test/KS-test 与真实数据对照
- 支持视觉模态、Jupyter 交互聊天组件与 Ollama 本地模型

## 适用场景

- 投放前用模拟受众离线评估数字广告
- 为搜索引擎或聊天机器人生成测试输入并评估结果
- 模拟焦点小组获取产品反馈与头脑风暴
- 生成可用于训练或机会分析的真合成数据

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: *TinyTroupe* is an experimental Python library that allows the **simulation** of people with specific personalities
> L15:  - **Advertisement:** TinyTroupe can **evaluate digital ads (e.g., Bing Ads)** offline with a simulated audience be

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/TinyTroupe 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 7696 --> 7795
    line [7704, 7710, 7713, 7715, 7718, 7720, 7726, 7729, 7734, 7740, 7742, 7744, 7749, 7759, 7762, 7765, 7768, 7767, 7770, 7776, 7778, 7781, 7785, 7786, 7787]
```

2026-11-24 7,704 → 2026-12-23 7,787（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `3af2e481339e` · [字段定义](../../DATASET.md)*
