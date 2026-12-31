# syed-waleed-ahmed/Campaign-Forge

⭐ 11 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/syed-waleed-ahmed/Campaign-Forge) · [官网](https://syed-waleed-ahmed.github.io/Campaign-Forge/) · 个人维护

**多 agent 营销平台：从产品简报生成有证据引用的完整营销活动**

以 Python 包、CLI、Streamlit Web 应用与 FastAPI 服务四种形态提供，共享同一引擎：规划器选择工作流模板，28 个 agent 以 DAG 并行执行，critic 对弱输出打回修订，引擎逐步 checkpoint，触及免费额度限流时暂停续跑。产出研究、定位、渠道计划、文案、广告、社媒日历、邮件等带类型校验的工件，每条声明标注来源，数字由代码而非模型计算。FREE_ONLY 模式拒绝非免费供应商，全程可跑在免费额度上；无 key 时用离线模拟 provider，输出标注 SIMULATED。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 28 个 agent、14 个工作流模板，DAG 并行执行与人工审批门
- 逐步 checkpoint，限流时暂停续跑而非重跑
- 研究声明附真实检索证据，数字与指标由代码计算
- 纯免费额度运行（Groq/Wikipedia/Streamlit Cloud），FREE_ONLY 默认拒绝付费供应商

## 适用场景

- 为产品简报生成一份经审校、带引用的完整营销活动
- 小团队免费用多 agent 工作流产出文案与广告变体
- 从自己的 CSV 计算营销指标并生成复盘报告

## 场景标签

`多智能体` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A multi-agent marketing platform that turns a product brief into a reviewed, evidence-backed campaign, and runs en
> L32: - typed, validated artifacts: research, positioning, a channel plan, copy, ads, a social calendar, emails, image pr
> L56: |**Engine**|Parallel DAG execution, declarative conditions, bounded critic review and revision, human approval gate

## 星数曲线

```mermaid
xychart-beta
    title "syed-waleed-ahmed/Campaign-Forge 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-31"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-21 10 → 2026-12-31 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `cccff38c7eb2` · [字段定义](../../DATASET.md)*
