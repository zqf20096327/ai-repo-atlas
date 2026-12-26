# langchain-ai/lca-langsmith-essentials

⭐ 11 · Python · 推送 2026-12-02 · [GitHub](https://github.com/langchain-ai/lca-langsmith-essentials) · 组织维护

**LangSmith Essentials 课程仓库：用披萨店 Agent 学链路追踪与评测**

LangChain Academy 的 LangSmith Essentials 课程配套练习仓库，围绕一个虚构披萨店 Agent（LangSlice）展开：回答店铺问题并接受订餐，每次运行均将 trace 发送到 LangSmith。仓库提供两套实现（LangGraph 版与 Claude Agent SDK 版），内置两个故意埋下的 bug，学员通过阅读 trace 定位并在课程模块中修复；同时提供数据集评测脚本、预录 trace 上传/下载工具，以及 Module 4 的 LLM-as-a-judge 情感评测器构建练习。需配置 API key，仓库根目录无需安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一系统提示、9 个工具与两个 bug 的双实现（LangGraph 与 Claude Agent SDK）
- 每次运行自动上报 trace 到 LangSmith，练习基于 trace 排障
- eval.py 基于数据集回放并用 stock_evaluator.py 打分
- 预录 trace 可上传复现，无需自行生成对话

## 适用场景

- 学习 LangSmith 的追踪、数据集与评测功能
- 练习从 trace 中定位 agent 行为 bug
- 搭建 LLM-as-a-judge 评测器并迭代评测提示词

## 场景标签

`教程课程` `模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: The course repo for **LangSmith Essentials**. LangSlice is a fictional pizzeria, and
> L7: The agent ships with two deliberate bugs. Finding them in the traces is the exercise.

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/lca-langsmith-essentials 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-20", "2026-12-26"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-02 10 → 2026-12-26 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `9de3d5faa3f9` · [字段定义](../../DATASET.md)*
