# tomerglick57/Jevstiller

⭐ 94 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/tomerglick57/Jevstiller) · [官网](https://jevstiller.pages.dev) · 个人维护

**给重复调用 Jev 分类接口的服务，在本地蒸馏出替代小模型**

一个位于业务服务与 Jev 分类 API 之间的代理层：先用 Jev 的答案及其完整概率分布在线训练一个小型本地模型（冻结句向量编码器 + 分类头），以 Clopper–Pearson 有限样本界在用户设定的 disagreement 预算内选定路由阈值，确信的请求本地以 ~15 ms 返回 Jev 格式答案，不确定、新分布与 2% 审计流量继续转发 Jev；审计超预算时自动回退全部转发。通过 pip 或 Docker 安装，Python 3.10+，CPU 即可运行，附管理 CLI、Prometheus 指标与 Kubernetes 清单。README 明确指出与 Jev 的一致不等于准确。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Jev 答案与概率分布在线蒸馏本地学生模型，无需预先标注数据
- 以 Clopper–Pearson 精确界保证与 Jev 的一致率落在用户设定预算内，并永久审计、违约自动回退
- 以 drop-in 代理运行：服务端只需改 BASE_URL，本地答案带 x-jevstiller-source 标头
- 提供 Prometheus /metrics、admin CLI、TOML 配置、Docker 镜像与 Kubernetes 清单

## 适用场景

- 把高频重复的分类调用（意图路由、是/否判断）部分下沉到本地以降低延迟
- 无外网出口的内网机器上继续使用 Jev 风格的分类答案
- 按预算可核查地复现外部分类 API 的行为
- 通过 admin API 监控审计一致率与本地命中率

## 场景标签

 · 领域:LLM 基础设施/推理优化

## 证据(README 行号)

> L15: Put Jevstiller in front of a repeated Jev classification call. At first every request still goes to Jev. From Jev's
> L17:  Your services call Jevstiller instead of Jev. Most requests are answered by the local model in about 16 ms; the un
> L147:  A request goes to the router. Confident, in-distribution input is answered by the local student; uncertain, novel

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1d3ddf1b17db` · [字段定义](../../DATASET.md)*
