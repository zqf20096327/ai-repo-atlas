# hpoenixf/fundlix

⭐ 60 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/hpoenixf/fundlix) · [官网](https://hpoenixf.com/fundlix/) · 个人维护 · 中文 README

**自托管投资研究工作台：报告结论可回查原始证据**

面向财富管理与投资研究的自托管工作空间：通过 CLI 或 Web 工作区提问，生成带引用来源的研究报告，可回溯到原始 PDF 页面并重新打开同一记录。核心机制包括持久化执行与运行记录（RUN_ID 可复现读取）、证据回查、定时研究与答案评审（Eval）。离线示例无需模型密钥与数据库；真实研究需自行配置授权的模型与工具。不执行交易，可信插件本地运行的 JavaScript 无沙箱隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 研究报告可回查原始证据（PDF 页面级溯源），支持重开同一 Run 记录
- 持久化执行与检查点机制，任务结果可保存与恢复
- Fundlix Eval 支持模型或人工评审已保存的答案
- 提供 Agent/CLI、Data、Eval、Suite、DevOps 五个模块组成的生态

## 适用场景

- 家庭财务决策对比与现金流缓冲计算
- 投资研究报告引用来源的核验与回查
- 将两份财务文件整理为可复算的图表
- 开发任务与验收证据的关联检查

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: **A self-hosted personal finance workspace for comparing household decisions and tracing investment research back to
> L62: |**Fundlix Agent / CLI**|Ask a research question, check the cited sources, and reopen the same report.|CLI guide|
> L108: No trade execution. Verify findings against original sources. Trusted plugins run local JavaScript without a sandb

## 星数曲线

```mermaid
xychart-beta
    title "hpoenixf/fundlix 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 53 --> 62
    line [54, 57, 58, 59, 61, 60, 60]
```

2026-12-18 54 → 2027-01-02 60（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `56854d6c66d5` · [字段定义](../../DATASET.md)*
