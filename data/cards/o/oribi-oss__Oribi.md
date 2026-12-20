# oribi-oss/Oribi

⭐ 24 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/oribi-oss/Oribi) · 个人维护

**为 pandas DataFrame 生成 AI 可用数据画像与上下文的 Python 库**

Oribi 是一个开源 Python 库：对 pandas DataFrame 做本地画像，输出数据集形状、列缺失度与基数、语义角色、候选键与粒度、列间关系、SQL 指标定义、聚合建议及分析警告等结构化上下文，供 AI 辅助分析、SQL 生成或图表使用。关键机制包括证据绑定的推断、基于名称与声明的数值语义类型（经纬度/计数/标识符等）、可加性判定（additive/semi_additive/non_additive/uncertain）及通过 df.attrs 注入源知识。画像全程本地运行，不上传原始数据，不绑定特定模型或 AI 服务。推断结果为非保证的估计，需结合证据确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地画像 DataFrame，生成可放入 AI 提示的紧凑上下文（to_context()）
- 证据绑定的语义角色、候选键、粒度与关系推断
- 度量可加性分类（可加/半可加/不可加/不确定）与余额、温度、坐标等名称启发式
- 支持经 df.attrs 声明语义类型与可加性元数据

## 适用场景

- 在把数据交给 AI 分析前生成本地画像上下文
- 辅助 SQL 指标定义与聚合建议生成
- 数据探索时发现重复行、时间序列缺口、高基数等警告
- 不共享原始数据的前提下向 AI 工具描述数据集

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: Oribi is an open source Python library that profiles a pandas DataFrame and turns what it finds into structured anal
> L7: Use that context as a starting point for AI assisted analysis, SQL generation, charting, or your own data exploratio

## 星数曲线

```mermaid
xychart-beta
    title "oribi-oss/Oribi 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-18", "2026-12-20"]
    y-axis "stars" 21 --> 26
    line [22, 24, 25, 24, 24]
```

2026-12-03 22 → 2026-12-20 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `ca1304de4987` · [字段定义](../../DATASET.md)*
