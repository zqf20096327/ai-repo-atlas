# estelledc/langchain-langgraph-langsmith-tutorial

⭐ 44 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/estelledc/langchain-langgraph-langsmith-tutorial) · 个人维护 · 中文 README

**LangChain/LangGraph/LangSmith Agent 工程离线入门教程**

以一套离线、无需 API Key 的最小研究助手为起点的教程仓库：从普通 Python Workflow 出发，横向对比 LangChain create_agent、自定义 LangGraph 与可选 Deep Agents，分四个阶段共 15 个可执行实验（00–14），覆盖数据结构与工具安全、运行时与上下文隔离、检索引用与长期记忆、观测与评测部署。内置 ToolPolicy 权限白名单、SHA-256 证据哈希、四态评测（PASS/FAIL/UNKNOWN/ERROR）与 18 次离线回归评测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线默认路径无需 API Key，评测结果确定性可复现
- 15 个代码实验按工程依赖分四阶段组织
- 同一套 RunRequest 结构跑 Workflow 与 LangGraph 两套运行时
- 四态评测与 18 次离线回归用例

## 适用场景

- 入门学习 LangChain/LangGraph 的 Agent 工程方法
- 在接入云端模型前先用离线用例跑通评测与回归
- 参考工具权限白名单与检索引用的工程实现

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L1: # Agent Engineering Lab
> L7: 这个仓库换了一种做法：先用一套**完全离线、无需 API Key** 的最小研究助手把输入输出结构、工具安全、状态流转、检索引用和自动化评测跑通，再把普通 Python Workflow、LangChain `create_agen
> L34: 全站共 **15 个代码支撑的实验（`00` – `14`）**，按工程依赖分成四个阶段（完整目录见 labs/README.md）：

## 星数曲线

```mermaid
xychart-beta
    title "estelledc/langchain-langgraph-langsmith-tutorial 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-31", "2027-01-02"]
    y-axis "stars" 41 --> 45
    line [42, 43, 44, 44]
```

2026-12-03 42 → 2027-01-02 44（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `45fc5f7eefc3` · [字段定义](../../DATASET.md)*
