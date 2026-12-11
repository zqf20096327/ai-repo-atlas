# hpoenixf/open-etf-agent

⭐ 52 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/hpoenixf/open-etf-agent) · [官网](https://hpoenixf.com/eff-agent-article/open-etf-agent) · 个人维护 · 中文 README

**逐模块构建 ETF 投研 Agent 的自托管研究工作台与教程**

一个自托管的 ETF 与基金研究工作空间，包含 CLI 工具、浏览器工作区和可选部署组件：支持网页/PDF 证据采集、金融图表、定时研究、本地持仓台账比对，以及可复现的财务报告重算。默认示例无需模型 key 即可离线运行；实时研究需用户自行配置授权的 provider 与预算。仓库同时提供中英双语架构系列文章，按六层模块矩阵讲解系统的 0→1 构建过程，文章链接注明不等于实现完成度。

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

- 六层模块体系（输入/上下文/执行/工具/交付/界面），模块与文章对应
- 默认离线示例无需模型 key，每次运行生成 report.md、manifest.json 与 run.jsonl 可追溯执行轨迹
- ETF 快照对比、持仓台账穿透分析与可复现财务报告 CLI
- Web/PDF 证据分级（原始读取/部分读取/仅链接）与来源可回读验证

## 适用场景

- 学习 Agent runtime、checkpointing 等机制的工程实现
- 用自己的文档搭建研究项目并生成带证据的报告
- 本地比对 ETF 快照与个人持仓的费率、行业权重
- 定时运行每日研究观察并生成摘要邮件（需自行部署配置）

## 场景标签

`金融量化` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L13: **Open ETF Agent is a self-hostable research workspace for ETFs and funds.** Configure the live workspace for web/P
> L41: |L3 Agent decisions & execution|Worker · Admission · Gateway · Runtime · Hooks · Run Control · Main → Child · Child
> L84: **Ready to use a real model?** Do not add `--live` to the demo command. Use the research project entry: first impor

## 星数曲线

```mermaid
xychart-beta
    title "hpoenixf/open-etf-agent 星数(近 8 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 18 --> 55
    line [21, 27, 28, 30, 31, 33, 52, 52]
```

2026-11-12 21 → 2026-12-11 52（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5d36a879299f` · [字段定义](../../DATASET.md)*
