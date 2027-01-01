# Navarre-AI/pythia

⭐ 16 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Navarre-AI/pythia) · [官网](https://navarre.ai/apps/pythia) · 组织维护

**面向 FileMaker 用户的对话式报表生成应用**

连接任意开启 OData 的 FileMaker Server 文件，用户用自然语言提问，应用将所选表通过 OData 同步到 Fly.io 账户中的 DuckDB 副本，由 AI 生成查询、DuckDB 确定性计算结果，返回数字、图表与可打印报表。保存的报表重跑 SQL 时不调用 AI。安装为一条命令，部署到用户自己的 Fly.io 账户，源码落在本地 git 仓库可自行修改；本地运行需 Node 24+，需自备 Anthropic 或 OpenAI 的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 写查询、DuckDB 计算结果，数字来自确定性引擎，答案下方标注无法核实的数字
- OData 同步到自有 Fly 账户的 DuckDB 副本，支持增量同步
- Settings 中可预览每次发往 AI 提供商的调用内容并保留最近 500 条
- 安装脚本将完整源码与 fly.toml 放入本地 git 仓库，可本地运行或 fly deploy

## 适用场景

- 对 FileMaker 数据库用自然语言提问并获得带图表的报表
- 保存报表后随数据更新自动重算数字
- 在企业自有 Fly.io 账户中自托管报表服务并控制隐私

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Pythia is a reporting app for FileMaker that you talk to. Point it at any
> L48: 1. **FileMaker is the source of truth.** The AI writes the queries, and DuckDB
> L61: Node + Express, one npm dependency, and a web UI in a single file. Pythia

## 星数曲线

```mermaid
xychart-beta
    title "Navarre-AI/pythia 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-03 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3c7004b3429a` · [字段定义](../../DATASET.md)*
