# rush86999/atom

⭐ 913 · Python · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/rush86999/atom) · 个人维护

**自托管业务 AI Agent 平台：教学式训练+审批治理**

面向企业的开源自托管 AI Agent 平台，采用单租户本地部署模式。核心机制包括：将业务规则、字段映射与文档格式指令保存为可复用"课程"来训练选定 agent（不重训底层模型）；人工审批检查点、权限与策略检查嵌入执行路径；持久化任务在等待与重启后可恢复；结果保留来源与操作溯源。示例工作流读取 CSV 生成带计算依据的 DOCX，且样例不调用生成式模型。需要 Git、Make、Python 3.11–3.13、Node.js 20.9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可复用教学机制：接受的修正成为后续工作的课程
- 人工审批检查点与持久审计记录嵌入执行路径
- 支持长时间等待与重启后恢复的持久化任务
- BYOK 模型配置，支持本地 OpenAI 兼容端点

## 适用场景

- 按自有定价规则生成可审阅的销售报价单
- 用发票、采购单与收货记录核对账单
- 需要审批留痕的业务自动化流程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L23: which actions require approval. Atom is an open-source, self-hosted platform
> L43: - **Bring your own model.** Configure a supported provider or local
> L90: actions and authority. Atom brings AI governance into the execution path through

## 星数曲线

```mermaid
xychart-beta
    title "rush86999/atom 星数(近 10 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-12-02", "2026-12-06"]
    y-axis "stars" 908 --> 916
    line [909, 911, 915, 914, 915, 914, 913, 912, 913, 913]
```

2026-11-06 909 → 2026-12-06 913（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2f0bcde118b5` · [字段定义](../../DATASET.md)*
