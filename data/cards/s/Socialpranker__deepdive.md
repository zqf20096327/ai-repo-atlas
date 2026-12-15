# Socialpranker/deepdive

⭐ 252 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Socialpranker/deepdive) · [官网](https://socialpranker.github.io/deepdive/) · 个人维护

**Claude Code 的 13 阶段结构化深度研究技能**

以 Claude Code Skill 形式提供的研究流水线：将一句研究请求展开为 13 个阶段，包含计划评审门（3.7）、并行子代理搜索（带目标检查与无进展熔断）、claims-ledger 三角验证、证据相关性过滤（5.5）与忠实性核查（6.5）、多角度红队、决策走查等环节，产出可复访的文件夹（plan.md、claims.csv、sources.csv、报告）。含 106 个报告区块模板、29 个搜索通道、460+ 统计源、47+ 免鉴权 API 目录与每周端点自动校验。脚本 validate_phases.py 会校验各阶段产物是否落盘，未通过则不允许报告完工。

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

- 13 阶段流水线，按任务将 Opus/Sonnet/Haiku 路由到不同阶段并预估成本
- 搜索为有界循环：目标检查、无进展熔断、least-to-most 分解
- CRAG 式证据过滤与 RAGAS/ALCE 式忠实性核查，输出 SUPPORTED/PARTIAL/UNSUPPORTED
- validate_phases.py 强制校验阶段产物，跳过阶段将阻断完工

## 适用场景

- 把一次性研究请求变成可复访、带出处的研究文件夹
- 在决策前验证假设并逐条核查引用是否真实支撑结论
- 为技术选型（如 Postgres 复制 vs CDC 工具）做结构化调研

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: ### A structured meta-research skill for Claude Code
> L27: A Claude Code skill that turns **"research this topic"** into a ** 13 -phase pipeline** with hypothesis testing, pa

## 星数曲线

```mermaid
xychart-beta
    title "Socialpranker/deepdive 星数(近 12 点)"
    x-axis ["2026-11-16", "2026-11-20", "2026-11-21", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-15"]
    y-axis "stars" 239 --> 385
    line [373, 259, 258, 257, 252, 251, 252, 251, 252, 253, 252, 252]
```

2026-11-16 373 → 2026-12-15 252（-121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `7d821ce06950` · [字段定义](../../DATASET.md)*
