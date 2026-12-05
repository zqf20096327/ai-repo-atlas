# tomerglick57/Jevstiller

⭐ 88 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/tomerglick57/Jevstiller) · [官网](https://jevstiller.pages.dev) · 个人维护

**为开发者的重复 Jev 分类调用在线蒸馏本地模型并代理应答**

以 drop-in 代理形式部署在服务与 Jev 分类 API 之间：前期请求照常转发给 Jev，并利用其完整概率分布在本地流量上训练小模型；本地模型与 Jev 的一致率通过 Clopper–Pearson 有限样本界控制在用户设定的预算内（默认 98%），不确定或陌生输入及 2% 审计流量仍转发 Jev，审计超限时自动回退。支持 pip 与 Docker 安装，提供 TOML 配置、admin API/CLI、Prometheus 指标与 Kubernetes manifest。README 声明与 Jev 的一致率不等于准确率。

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

- 在用户自有硬件上从 Jev 回答在线训练本地学生模型
- 以有限样本界保证本地应答与 Jev 的一致率在设定预算内
- 代理保持 Jev 响应格式，无需修改调用方代码
- 提供 Prometheus /metrics、admin CLI、备份与 Docker/K8s 部署

## 适用场景

- 把现有调用 Jev 的服务改为本地代理以降低单次分类延迟
- 在无外网出口的环境运行重复分类任务
- 按设定一致率预算裁剪对单一外部 API 的依赖

## 场景标签

 · 领域:LLM 基础设施/推理优化

## 证据(README 行号)

> L15: Put Jevstiller in front of a repeated Jev classification call. At first every request still goes to Jev. From Jev's
> L103: Operations: a TOML config, an admin API and CLI (`jevstiller admin ...`), Prometheus `/metrics`, `/readyz`, JSON l
> L147:  A request goes to the router. Confident, in-distribution input is answered by the local student; uncertain, novel

## 星数曲线

```mermaid
xychart-beta
    title "tomerglick57/Jevstiller 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05"]
    y-axis "stars" 70 --> 89
    line [71, 76, 80, 81, 83, 84, 85, 86, 87, 88, 88]
```

2026-11-02 71 → 2026-12-05 88（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `adb8ef215534` · [字段定义](../../DATASET.md)*
