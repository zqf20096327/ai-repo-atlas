# noah-chelednik/llm-export-analytics

⭐ 10 · Python · Apache-2.0 · 推送 2026-06-08 · [GitHub](https://github.com/noah-chelednik/llm-export-analytics) · [官网](https://www.linkedin.com/in/noah-t-g-chelednik-320759165/) · 个人维护

**本地分析 ChatGPT/Claude 导出数据的使用度量工具包**

面向个人用户的隐私优先分析工具包：读取 ChatGPT 与 Claude 的官方导出 ZIP，重建对话路径并归一化，生成模型使用时间线、提示技巧追踪、主题分类与成本效率指标（POD/DLOD/POE）。全部处理本地运行，无网络调用，默认输出不含消息内容的隐私最小化 CSV，内容分析需显式 --include-content。以 Python 脚本形式提供，附带论文 PDF 与可复现的示例输出。作者声明结果依赖平台导出格式，主题分类基于关键词匹配。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型采用时间线：按月统计所用模型及切换比例
- 提示技巧追踪与成本效率指标（POD/DLOD/POE）
- 隐私优先：本地运行、无网络调用，默认最小化 CSV
- 附 4 篇论文 PDF 与可复现示例输出

## 适用场景

- 量化自己数年间使用 ChatGPT/Claude 的模型迁移轨迹
- 评估订阅成本下的产出效率与提示技巧演进
- 在不上传对话数据的前提下做使用分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L18: The tools turn raw export data into model-adoption timelines, topic breakdowns, prompt-technique tracking, and cost
> L125: Run the basic scripts with `--include-content` first, then see the Deep Analysis Guide for the full pipeline: mode

## 星数曲线

```mermaid
xychart-beta
    title "noah-chelednik/llm-export-analytics 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-09"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-06 10 → 2026-12-09 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `14489ea068db` · [字段定义](../../DATASET.md)*
