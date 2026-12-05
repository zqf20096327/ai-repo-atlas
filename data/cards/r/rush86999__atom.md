# rush86999/atom

⭐ 913 · Python · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/rush86999/atom) · 个人维护

**自托管业务 AI Agent 平台，带治理与人工审批**

Atom 是一个开源（AGPL v3）自托管的 AI Agent 平台，面向企业业务自动化。核心机制包括：以可复用'教学'方式向 Agent 注入业务规则、字段映射与上下文；内置 AI 治理，含权限、策略检查、人工审批检查点与审计记录；支持持久化工作流，任务可在等待和重启后恢复；可配置自有模型或本地 OpenAI 兼容端点，示例无需模型或云密钥即可运行。单租户部署模型。安装需 Git、Make、Python 3.11–3.13、Node.js 20.9+，通过 make 命令从源码运行。README 明确其通用自主能力仍是开发目标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- teach-and-correct：业务规则与纠正可保存为可复用教学
- 人工审批检查点、策略检查与持久审计记录
- 持久化工作流：任务跨等待与重启恢复
- BYOK 模型路由与本地 OpenAI 兼容端点

## 适用场景

- 根据价目表自动生成报价单并保留来源依据
- 将发票与采购、收货记录核对后产出核验文档
- 需要人工审批与审计的业务自动化流程
- 教学 Agent 沿用本公司的字段映射与商业条款

## 场景标签

 · 领域:企业 AI Agent / 治理

## 证据(README 行号)

> L1: # Atom — Open-source AI agents with built-in governance
> L17: Atom helps you build AI agents around the way your team works: the files they
> L19: your approval. It is open source and self-hosted, with business automation and

## 星数曲线

```mermaid
xychart-beta
    title "rush86999/atom 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-12-02", "2026-12-05"]
    y-axis "stars" 908 --> 916
    line [910, 909, 911, 915, 914, 915, 914, 913, 912, 913, 913]
```

2026-11-02 910 → 2026-12-05 913（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `04eb6f6db518` · [字段定义](../../DATASET.md)*
