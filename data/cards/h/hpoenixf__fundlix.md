# hpoenixf/fundlix

⭐ 60 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/hpoenixf/fundlix) · [官网](https://hpoenixf.com/fundlix/) · 个人维护 · 中文 README

**自托管个人理财研究工作台：报告结论可回查原始证据**

面向个人与家庭财富管理场景的自托管研究工作台，核心是让投资研究报告中的结论可回溯到原始证据（如 PDF 页面）。由 CLI、数据读取、评测、DevOps 等模块组成；Agent 执行路径覆盖请求→上下文→执行→原始证据→保存→重开。离线 CLI 需 Node.js 22/24/26 特定版本，自托管需 Node 26 或 Docker（Engine 28+）与 PostgreSQL。不执行交易，可信插件本地 JavaScript 无沙箱。前身为 Open ETF Agent，作者自述有 10 年软件开发经验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 报告结论可回查原始 PDF 页面证据，结果可重开复现
- 提供离线合成示例，无需 API key、账户或数据库
- 生态含 CLI/Data/Eval/Suite/DevOps 五类工具
- 支持 docker compose 自托管与从源码构建运行

## 适用场景

- 对基金/ETF 做研究并核验报告引用的原始来源
- 自托管一个个人财务与投资研究工作台
- 评估已保存的研究回答而无需重复提问
- 跟踪家庭现金流与储蓄缓冲测算

## 场景标签

`金融量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **A self-hosted personal finance workspace for comparing household decisions and tracing investment research back to
> L62: |**Fundlix Agent / CLI**|Ask a research question, check the cited sources, and reopen the same report.|CLI guide|
> L104: Request → authority and context → execution → original evidence → save → reopen or deliver. Execution path and exe

## 星数曲线

```mermaid
xychart-beta
    title "hpoenixf/fundlix 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 53 --> 62
    line [54, 57, 58, 59, 61, 60, 60]
```

2026-12-18 54 → 2026-12-31 60（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `55a5de39ef83` · [字段定义](../../DATASET.md)*
