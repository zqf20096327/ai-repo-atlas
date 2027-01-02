# f4roukb/open-data-sci

⭐ 38 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/f4roukb/open-data-sci) · 个人维护

**自托管数据科学 AI agent：从数据到模型全程自动完成**

在自有基础设施上运行的开源数据科学 agent：接收数据与目标后自主完成探索、特征工程、建模、评估，产出可检查的 notebook、图表与文件。支持 TUI、Python SDK、Jupyter notebook 与 FastAPI 服务四种使用方式；代码在沙箱内核中逐格执行，数据集画像存为 Markdown 供后续会话复用。可部署为 AWS 多租户服务（S3/DynamoDB/Bedrock AgentCore），MIT 许可；Windows 上无沙箱（需 WSL2），AWS 部署缺少部分桌面功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全流程自主：探索、清洗、特征工程、建模、评估、可视化与报告
- 最多 3 个并行 worker，同工作区 agent 可互相发现与通信
- 12 个内置方法论 skills，可按开放 Agent Skills 格式扩展
- 沙箱执行与数据库密码隔离，查询结果存为 Parquet

## 适用场景

- 让 agent 完成数据集首轮探索与基线建模
- 参加 Kaggle 类数据竞赛并生成提交文件
- 在自有 AWS 账户内多租户部署分析服务
- 把 agent 以 A2A/HTTP 方式集成进自家产品

## 场景标签

`数据分析` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L9: **The open-source data scientist you run on your own infrastructure, with the model you choose.**
> L11: Give OpenDataSci your data and a goal. It explores, engineers features, trains and evaluates models, and hands you 

## 星数曲线

```mermaid
xychart-beta
    title "f4roukb/open-data-sci 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-28", "2027-01-02"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-12-03 37 → 2027-01-02 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `142d8640fc4e` · [字段定义](../../DATASET.md)*
