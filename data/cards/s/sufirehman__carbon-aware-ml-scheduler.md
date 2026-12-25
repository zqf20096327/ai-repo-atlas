# sufirehman/carbon-aware-ml-scheduler

⭐ 19 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/sufirehman/carbon-aware-ml-scheduler) · [官网](https://carbon-aware-ml-scheduler.vercel.app) · 个人维护

**按英国电网碳强度与电价为 GPU 训练任务找低碳低价执行窗口**

面向自有 GPU 的家庭设备、小型团队与 GPU 市场主机，根据 NESO 碳强度预报（14 个 DNO 区域或邮编）与 Octopus Agile 半小时电价，计算任务即时运行与截止时间前最低价窗口的成本对比，并生成可分段的暂停-恢复计划。提供 Python 库（CarbonScheduler）、Streamlit/Next.js 多页分析面板与 FastAPI 服务；能耗按 GPU 额定功率加 150W 主机开销估算。碳信号为平均碳强度而非边际强度；云 GPU 与固定费率下只能测量不能移峰。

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

- 48 小时英国区域碳预报与 Octopus Agile 分区电价结合定价
- 分段计划：任务可拆成多块暂停-恢复，在截止时间前完成
- pip 安装的 Python 库，CarbonScheduler 返回最佳窗口与碳节省百分比
- 源于 IEEE EEEIC 2026 同行评审研究，含 Q-learning 调度器实验

## 适用场景

- 在 Octopus Agile 时段电价下估算 GPU 训练任务的真实电费
- 为可中断的训练任务寻找截止时间前的最低价/低碳执行窗口
- 查看英国电网 14 区域碳预报与清洁时段热力图

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L9: CAML-TC cuts the electricity bill of people who run their own GPUs on a UK time-of-use tariff
> L13: It is for home AI rigs, small teams with their own GPU servers, and GPU marketplace hosts. It is
> L41: - **UK regional forecasts:** NESO's 48h forecast for the 14 DNO regions or an outward postcode,

## 星数曲线

```mermaid
xychart-beta
    title "sufirehman/carbon-aware-ml-scheduler 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ae33f4178bae` · [字段定义](../../DATASET.md)*
