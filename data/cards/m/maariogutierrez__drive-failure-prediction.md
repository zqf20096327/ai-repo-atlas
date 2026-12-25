# maariogutierrez/drive-failure-prediction

⭐ 3 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/maariogutierrez/drive-failure-prediction) · 组织维护

**基于 Backblaze SMART 数据提前 30 天预测硬盘故障**

由马德里理工大学团队构建的硬盘故障预测项目：用 DuckDB 流水线处理 Backblaze 公开的 2.4 亿条每日 SMART 记录并生成特征，经校准的模型标记风险硬盘并对每条告警给出解释。数据按时间切分训练/测试，在 2025 年数据上相比故障后才更换的策略降低 25.5% 维护成本。运行需 uv、16 GB 内存与约 18 GB 磁盘；数据许可要求引用 Backblaze，代码为 MIT 许可。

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

- DuckDB 流水线处理 2.4 亿条 Backblaze SMART 记录
- 模型输出成本感知的告警并附逐条解释
- 按时间切分数据，避免随机切分造成的泄漏
- 报告中说明品牌盲区：Toshiba/WDC/HGST 不报告 SMART 187/188

## 适用场景

- 为数据中心制定硬盘提前更换计划
- 复现基于公开 SMART 数据的故障预测实验
- 评估简单 SMART 规则告警与成本感知模型的差异

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Predicts hard-drive failures 30 days ahead, so drives are replaced before they break.**
> L15: A DuckDB pipeline turns 240 million daily SMART records from
> L19: fail. It is built for storage operators who want to plan replacements.

## 星数曲线

```mermaid
xychart-beta
    title "maariogutierrez/drive-failure-prediction 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f53df0cbdc37` · [字段定义](../../DATASET.md)*
