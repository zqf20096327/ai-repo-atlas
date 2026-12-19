# oribi-oss/Oribi

⭐ 24 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/oribi-oss/Oribi) · 组织维护

**为 AI 分析生成 DataFrame 数据画像与结构化上下文的 Python 库**

Oribi 是一个本地运行的 Python 库，对 pandas DataFrame 做画像并输出结构化分析上下文，内容包括数据集概况、列的语义角色推断、候选键、可能的数据粒度、列间关系与 SQL 指标定义、分析警告等。所有推断附带证据且为确定性启发式，默认导出不包含原始采样值，可选 include_values 开启。提供 summary/to_markdown/to_dict/to_json/to_context 多种输出格式，并通过 ProfileOptions 控制计算范围。数据在本地处理，不向 AI 提供商发送数据行，也不依赖特定模型或 AI 服务。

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

- 本地画像 DataFrame，输出语义角色、候选键、粒度、关系与警告等结构化上下文
- 默认导出省略采样值与精确边界，降低敏感数据泄露面
- 确定性启发式推断，每条结论附带可核验证据
- ProfileOptions 可控制 top_k、行数上限等画像参数

## 适用场景

- 把数据集结构化摘要注入 AI 提示词后再开始分析或生成 SQL
- 在不上传原始数据的前提下让外部工具了解数据集结构
- 探索陌生数据集的键、粒度与数据质量问题

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Give AI a useful picture of your data before it starts analyzing it.**
> L5: Oribi is an open source Python library that profiles a pandas DataFrame and turns what it finds into structured anal
> L7: Use that context as a starting point for AI assisted analysis, SQL generation, charting, or your own data exploratio

## 星数曲线

```mermaid
xychart-beta
    title "oribi-oss/Oribi 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-18", "2026-12-19"]
    y-axis "stars" 21 --> 26
    line [22, 24, 25, 24, 24]
```

2026-12-03 22 → 2026-12-19 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `82fa8a6aed57` · [字段定义](../../DATASET.md)*
