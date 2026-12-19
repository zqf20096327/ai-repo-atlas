# agentscope-ai/QwenPaw-Data

⭐ 316 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/agentscope-ai/QwenPaw-Data) · 组织维护 · 中文 README

**面向企业的 agentic 数据分析系统：语义接地+受控执行+独立审查**

面向企业数据分析的 agentic 数据系统，由五个组件协作：DataBridge 维护本体、知识/元数据/用户图以完成语义接地；Skill-Hub 沉淀可复用分析方法；Host 将技能物化为 DAG 执行图并暴露 SQL/Python/文件/报告工具；Self-Judge 在独立上下文审查需求、过程与证据；RSI 将任务记录与用户反馈转化为经验证的修订。提供独立浏览器 Console、CLI、Headless HTTP+SSE 服务与可选 App 集成四种接入方式，本地安装无需登录或账号。README 自述在多个 benchmark 上有评测结果，但注明 Self-Judge 不保证结论正确。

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

- DataBridge 以本体+知识图+元数据图+用户图实现语义接地
- Host 将技能物化为 DAG 执行图，支持并行分支与工件溯源
- Self-Judge 在独立上下文审查需求、过程与证据
- RSI 将任务记录与反馈转化为经验证、可回滚的修订

## 适用场景

- 跟踪 DAU、收入等核心指标并定位异常波动的驱动因素
- 从数据取数到决策文档生成月度/季度业务报告
- 通过对话对业务问题做多维拆解与归因分析
- 作为平台团队将分析能力以 HTTP/SSE 服务集成到自有系统

## 场景标签

`数据分析` `模型评测` `知识图谱` · 领域:效率与自动化

## 证据(README 行号)

> L12: **QwenPaw-Data is an agentic data system built for enterprise data analysis.**
> L18: QwenPaw-Data 2.0 is organized around three design principles: the **data-native** principle treats the dataset as t
> L113: For interactive analysis, start with the standalone Console. For automation or integration, use the CLI or the Hos

## 星数曲线

```mermaid
xychart-beta
    title "agentscope-ai/QwenPaw-Data 星数(近 18 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 192 --> 319
    line [202, 204, 205, 206, 207, 208, 210, 211, 212, 213, 215, 219, 221, 220, 234, 266, 287, 309]
```

2026-11-20 202 → 2026-12-19 309（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1fcff63b416d` · [字段定义](../../DATASET.md)*
