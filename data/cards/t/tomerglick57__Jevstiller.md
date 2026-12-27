# tomerglick57/Jevstiller

⭐ 95 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/tomerglick57/Jevstiller) · [官网](https://jevstiller.pages.dev) · 个人维护

**在流量上实时蒸馏本地模型，替代重复的 Jev 分类调用**

一个部署在 Jev 分类 API 前的本地代理：初期所有请求转发给 Jev，从其返回的完整概率分布中训练小型本地模型；以用户设定的 agreement 预算（默认 98%）用 Clopper–Pearson 有限样本界选择路由阈值，未通过校验前全部转发，不确定输入与 2% 审计切片持续送回 Jev，审计失败自动回退。本地回答约 15–16 ms p50，兼容 Choice 与 Noul（yes/no）问题；提供 pip 包、Docker 镜像、TOML 配置、admin API/CLI、Prometheus metrics 与 Kubernetes manifest。仅转发 key 仍被 Jev 接受的请求；与 Jev 的一致性不等于准确性。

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

- 从 Jev 响应的完整概率分布在实时流量上训练本地学生模型
- Clopper–Pearson 有限样本界约束 disagreement 预算，审计失败自动全部回退 Jev
- 本地 CPU 回答约 15–16 ms p50，单进程约 130 条/秒，GPU 约 2,000 条/秒
- drop-in 代理：服务只需改 TYPESAFE_BASE_URL，代码零改动

## 适用场景

- agent 循环、classify-then-act 管道等连续重复分类调用，压缩延迟与外部 API 依赖
- 无外网出口（no egress）环境下的分类任务本地化
- 降低按次付费分类 API 的调用量与速率限制影响

## 场景标签

 · 领域:LLM 基础设施/推理优化

## 证据(README 行号)

> L15: Put Jevstiller in front of a repeated Jev classification call. At first every request still goes to Jev. From Jev's
> L99: - **Tasks:** every `Choice` question, and every yes/no (`Noul`) question, becomes a task, keyed by its exact instru
> L110: Operations: a TOML config, an admin API and CLI (`jevstiller admin ...`), Prometheus `/metrics`, `/readyz`, JSON l

## 星数曲线

```mermaid
xychart-beta
    title "tomerglick57/Jevstiller 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-27"]
    y-axis "stars" 85 --> 97
    line [86, 87, 88, 89, 90, 92, 93, 94, 95, 96, 95, 95]
```

2026-11-28 86 → 2026-12-27 95（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a10976191e29` · [字段定义](../../DATASET.md)*
