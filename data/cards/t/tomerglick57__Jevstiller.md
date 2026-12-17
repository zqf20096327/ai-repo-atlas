# tomerglick57/Jevstiller

⭐ 94 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/tomerglick57/Jevstiller) · [官网](https://jevstiller.pages.dev) · 个人维护

**把重复的分类调用蒸馏成本地小模型的 Jev 兼容代理**

部署在服务与 Jev API 之间的代理/库：先转发全部请求，从 Jev 返回的概率分布中在线训练本地学生模型（冻结句向量编码器 + 分类头），用 Clopper–Pearson 有限样本界校准路由阈值，保证与 Jev 的一致率在用户设定的预算内；不确定输入与 2% 审计流量继续转发 Jev，审计越界则自动回退。以 pip 包与 Docker 镜像提供，带 admin CLI、Prometheus 指标、Kubernetes manifest；README 声明一致率不等于准确率。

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

- 从 Jev 的完整概率分布在线训练本地学生模型，自动训练/影子测试/晋升
- Clopper–Pearson 有限样本界校准阈值，2% 永久审计通道，越界自动回退 Jev
- Drop-in 代理模式：服务不改代码，仅改 TYPESAFE_BASE_URL；本答案延迟约 15–16 ms
- 未就绪或未理解的请求原样转发（Score 问题、其他端点）

## 适用场景

- 把重复调用 Jev 的分类工作负载搬到本地硬件，减少 API 调用
- 无外网出口的内网环境运行分类服务
- 毫秒级延迟预算的 agent 循环或 classify-then-act 流水线
- 不想让每次分类依赖单一外部 API 与其速率限制

## 场景标签

 · 领域:LLM 基础设施/推理优化

## 证据(README 行号)

> L15: Put Jevstiller in front of a repeated Jev classification call. At first every request still goes to Jev. From Jev's
> L103: Operations: a TOML config, an admin API and CLI (`jevstiller admin ...`), Prometheus `/metrics`, `/readyz`, JSON l
> L109: - **stuntd** is the closest project. It is also a local Jev-compatible proxy that learns a head per question (on t

## 星数曲线

```mermaid
xychart-beta
    title "tomerglick57/Jevstiller 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 80 --> 95
    line [81, 83, 84, 85, 86, 87, 88, 89, 90, 92, 93, 94, 94]
```

2026-11-18 81 → 2026-12-17 94（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6cc32f05a776` · [字段定义](../../DATASET.md)*
