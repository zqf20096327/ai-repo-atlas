# sustainableaigroup/cleer-public

⭐ 21 · HTML · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/sustainableaigroup/cleer-public) · [官网](https://cleerdash.sustainableaigroup.com/) · 组织维护

**估算 AI 推理能耗与碳排放的公开数据仪表盘**

Sustainable AI Group 的 CLEER Dashboard 公开数据与代码仓库，用于估算封闭与开源模型 AI 推理会话的能耗与碳排放。指标覆盖能源、碳与水（含芯片制造、数据中心冷却、电网环节），支持 PUE、电网强度、模型开发摊销与输出冗长度调整等开关，数据模式含 51 个模型（35 闭源、16 开源）的聊天与 agentic 负载结果。软件与数据采用分离许可。方法论见 CLEER Technical Report。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按会话估算 51 个模型（35 闭源/16 开源）的能耗与碳排放
- 水指标覆盖芯片厂、数据中心冷却与电厂三部分，支持 AWARE 2.0 稀缺度加权
- 可切换模型开发摊销与输出冗长度校正
- 数据模式版本化（1.4.0），CSV 与 JSON 数据公开

## 适用场景

- 比较不同模型每次推理会话的能耗与碳足迹
- 按不同电网区域和冷却类型估算数据中心环境影响
- 查询各模型每百万输出 token 的价格

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Public data and code for the CLEER Dashboard by
> L4: Sustainable AI Group, which estimates the energy and carbon of
> L44: - Public launch of the CLEER Dashboard: 51 models (35 closed, 16 open) across chat and agentic

## 星数曲线

```mermaid
xychart-beta
    title "sustainableaigroup/cleer-public 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-20", "2026-12-22"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-12-10 20 → 2026-12-22 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `56cf95727238` · [字段定义](../../DATASET.md)*
