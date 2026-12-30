# agentscope-ai/QwenPaw-Data

⭐ 419 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/agentscope-ai/QwenPaw-Data) · 组织维护 · 中文 README

**企业数据分析的 agentic 系统：语义接地、可复用方法与受控执行**

面向企业数据分析的 agentic 数据系统：以数据集为分析基本单元，通过 DataBridge 管理企业语义、指标定义与元数据图，Skill-Hub 提供可复用分析方法，Host 以 DAG 执行图调度 SQL/Python 工具与报告生成，Self-Judge 在独立上下文审查需求、过程与证据，RSI 将任务记录与用户反馈转化为经验证的修订。提供独立浏览器 Console、CLI 与 Headless HTTP/SSE 引擎四种接入方式，本地安装无需登录或账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个组件：DataBridge/Skill-Hub/Host/Self-Judge/RSI 分工协作
- Host 将技能物化为 DAG 执行图，支持并行分支与工件溯源
- Self-Judge 在独立上下文审查需求、过程与证据
- RSI 修订需在版本控制与回滚路径下验证后生效

## 适用场景

- 监控 DAU、收入等核心指标并定位异常变化的区域或渠道
- 通过对话让 agent 完成从数据检索到决策报告的全流程分析
- 将任务记录沉淀为可复用的语义与分析方法
- 把分析能力以 HTTP/SSE 服务集成到自有前端或宿主系统

## 场景标签

`数据分析` `知识图谱` · 领域:效率与自动化

## 证据(README 行号)

> L12: **QwenPaw-Data is an agentic data system built for enterprise data analysis.**
> L18: QwenPaw-Data 2.0 is organized around three design principles: the **data-native** principle treats the dataset as t
> L118: |**Standalone Console**|Ask questions, inspect the steps, and open session reports and files|Analysts|Local browse

## 星数曲线

```mermaid
xychart-beta
    title "agentscope-ai/QwenPaw-Data 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 187 --> 440
    line [208, 210, 211, 212, 213, 215, 219, 221, 220, 234, 266, 287, 309, 316, 324, 358, 374, 381, 386, 395, 407, 408, 419]
```

2026-12-01 208 → 2026-12-30 419（+211）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `2dc200f64edf` · [字段定义](../../DATASET.md)*
