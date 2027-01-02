# Sandesh13fr/TCalc

⭐ 47 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Sandesh13fr/TCalc) · [官网](https://tcalc.younix.xyz/) · 个人维护

**为编码 agent 生成仓库地图与令牌预算计算的本地工具**

TCalc 扫描本地工作区，在给定令牌预算内生成仓库地图（含结构与符号摘要，不含源文件全文），并按扫描结果、目标与目录数据做模型比较与推荐。提供 VS Code/Open VSX 扩展、Commander CLI、JetBrains 插件 MVP 及 stdio MCP 服务器（实验性，仅本地模式），可生成 Cursor、Claude Code 等的规则文件与客户端配置。全部扫描与估算在本地运行，无遥测与源码上传；推荐分为 local-first 与 cloud-ok 两种隐私模式。基准测试覆盖三个任务，样本量小。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在令牌预算内生成仓库地图（repo-map.md）供编码 agent 作为起点
- 本地令牌估算：按文件、目录与语言统计，支持多种 ignore 规则叠加
- 模型比较与推荐，隐私模式保证 local-first 时仅推荐可本地运行的模型
- 通过 stdio MCP 暴露扫描、推荐、地图与报告能力，并生成 agent 规则文件

## 适用场景

- 给编码 agent 提供令牌预算内的仓库地图，减少其上下文消耗
- 在本地估算工作区各文件的令牌占用，找出令牌大户
- 按目标与成本比较候选模型并生成客户端配置
- 为 Cursor/Continue/Claude 等工具生成工作区规则文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10:  Give your coding agent a map of the repository before it starts reading files. TCalc scans your workspace and uses
> L141: ## Connect your coding agent
> L143: TCalc can expose the same scan, recommendation, repo-map, rules, and report capabilities over stdio MCP. It also g

## 星数曲线

```mermaid
xychart-beta
    title "Sandesh13fr/TCalc 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-21", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 44 --> 48
    line [46, 45, 46, 47, 47]
```

2026-12-04 46 → 2027-01-02 47（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `61b0a6b02d9f` · [字段定义](../../DATASET.md)*
