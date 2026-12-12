# sustainableaigroup/cleer-public

⭐ 20 · HTML · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/sustainableaigroup/cleer-public) · [官网](https://cleerdash.sustainableaigroup.com/) · 组织维护

**估算 AI 推理能耗与碳排放的公开数据仪表盘**

Sustainable AI Group 维护的 CLEER Dashboard 公开数据与代码仓库，用于估算封闭与开源模型 AI 推理的能耗与碳排放。覆盖 51 个模型（35 封闭、16 开源）的聊天与 agentic 负载，按会话输出能耗与碳排，可调节 PUE 与电网碳强度；支持计入模型开发阶段排放份额、按输出冗长度（verbosity）缩放输出 token。数据以版本化 schema 发布（1.0→1.2.0），软件与数据采用分开的许可证。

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

- 51 个模型（35 封闭、16 开源）每会话能耗与碳排估算
- 可调节 PUE 与电网碳强度的参数化计算
- 可选计入训练/研发排放份额与 verbosity 校正
- 版本化数据 schema 与带合成样例的 Factors 数据包

## 适用场景

- 比较不同开放/封闭模型在典型会话下的能耗与碳排
- 按部署地的电网碳强度与 PUE 调整估算结果
- 查阅各模型在测试批量下的硬件与能耗测量数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4: Sustainable AI Group, which estimates the energy and carbon of
> L37: - Public launch of the CLEER Dashboard: 51 models (35 closed, 16 open) across chat and agentic

## 星数曲线

```mermaid
xychart-beta
    title "sustainableaigroup/cleer-public 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-10 20 → 2026-12-12 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `2d890f2b1d2d` · [字段定义](../../DATASET.md)*
