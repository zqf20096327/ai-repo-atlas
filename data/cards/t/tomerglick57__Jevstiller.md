# tomerglick57/Jevstiller

⭐ 95 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/tomerglick57/Jevstiller) · [官网](https://jevstiller.pages.dev) · 个人维护

**在本地蒸馏 Jev 分类调用并代理应答，降低延迟与外部依赖**

以代理形式部署在应用与 Jev 之间：初期请求照常转发，从 Jev 返回的完整概率分布上训练本地小模型，并用 Clopper–Pearson 有限样本界在预留校准集上选取路由阈值，保证与 Jev 的不一致率不超过用户设定的预算（默认 2%）。不确定或陌生输入及 2% 永久审计流量继续转发给 Jev，审计违约时自动回退。提供 pip 安装、Docker 镜像、Kubernetes manifest、Prometheus 指标与 admin CLI。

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

- 从 Jev 的概率分布在流量上在线训练本地学生模型
- 阈值由有限样本界选取并在审计通道上持续复核
- 本地应答 ~15–16 ms（CPU p50），单进程约 130 条/秒
- 兼容 Jev 响应格式，服务无需改代码（改 BASE_URL 即可）

## 适用场景

- 代理循环中高频重复的分类调用以降低延迟
- 无外网出口环境下的分类决策
- 减少对单一外部 API 与限流的依赖

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: Put Jevstiller in front of a repeated Jev classification call. At first every request still goes to Jev. From Jev's
> L17:  Your services call Jevstiller instead of Jev. Most requests are answered by the local model in about 16 ms; the un

## 星数曲线

```mermaid
xychart-beta
    title "tomerglick57/Jevstiller 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 84 --> 97
    line [85, 86, 87, 88, 89, 90, 92, 93, 94, 95, 96, 95, 95]
```

2026-11-27 85 → 2026-12-26 95（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `437f4fc41d9d` · [字段定义](../../DATASET.md)*
