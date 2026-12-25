# tomerglick57/Jevstiller

⭐ 95 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/tomerglick57/Jevstiller) · [官网](https://jevstiller.pages.dev) · 个人维护

**将重复的 Jev 分类调用蒸馏为本地模型，在自有硬件上直接回答**

部署在服务与 Jev 分类 API 之间的代理层：先转发所有请求，再从 Jev 返回的完整概率分布中在线训练一个本地小模型，用 Clopper–Pearson 有限样本界在预留校准集上选择路由阈值，保证本地回答与 Jev 的分歧率不超过用户设定的预算（默认 2%），并保留永久随机审计通道，审计失败自动回退到 Jev。本地 CPU 回答约 15-16 ms。提供 pip 库、drop-in Docker 代理、admin CLI、Prometheus 指标与 Kubernetes manifest。README 提醒使用前阅读 TypeSafe 条款，并强调与 Jev 的一致不等于准确。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Jev 答案的概率分布在线蒸馏，无需预先标注数据
- 有限样本界（Clopper–Pearson）选择阈值，分歧预算可配置且持续审计
- drop-in 代理模式：服务不改代码，仅替换 TYPESAFE_BASE_URL
- 审计显示违约时自动全部回退 Jev

## 适用场景

- 代理循环中的高频分类调用，降低延迟与费用
- 无外网出口环境下的分类决策
- 不希望分类依赖单一外部 API 的服务

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L15: Put Jevstiller in front of a repeated Jev classification call. At first every request still goes to Jev. From Jev's
> L21: You already call Jev. Run Jevstiller next to your service and point the SDK at it; nothing else changes:
> L109: Operations: a TOML config, an admin API and CLI (`jevstiller admin ...`), Prometheus `/metrics`, `/readyz`, JSON l

## 星数曲线

```mermaid
xychart-beta
    title "tomerglick57/Jevstiller 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 84 --> 97
    line [85, 86, 87, 88, 89, 90, 92, 93, 94, 95, 96, 95, 95]
```

2026-11-26 85 → 2026-12-25 95（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `80d04bb95972` · [字段定义](../../DATASET.md)*
