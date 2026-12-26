# RayenFekih/sanad-agentic-rag

⭐ 9 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/RayenFekih/sanad-agentic-rag) · 个人维护

**面向伊斯兰文献的 Agentic RAG：检索带出处的经文与圣训证据**

一个开源 agentic RAG 系统，覆盖古兰经（含 tafsir 注释）与圣训语料：问题先经 guardrails（NeMo Guardrails、Presidio、注入分类器），再经 router 八路由分流与 planner 规划，古兰经与圣训两个 researcher 并行检索证据，reviewer 可追加检索，最终答案由存储记录组装而非模型生成，附出处、评级与归属。以 Python 库、MCP 服务器和 REST API（带演示页）三种方式复用。限制：源数据不含在仓库内需按出版方条款另行下载，嵌入调用产生费用，早期阶段且输出未经学者审查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent 检索并选择证据，但任何模型不撰写答案，文本逐字来自存储源
- 八路由 router 与四档 effort 设置（minimal/low/medium/high）控制流程
- 三种复用接口：Python 库、MCP 服务器（ask/search/get_ayah/get_hadith）、REST API
- 可选拍子：API key、限流与 token 上限、NeMo Guardrails 与本地注入分类器

## 适用场景

- 为自己的应用提供带引用的古兰经与圣训检索
- 把经文与圣训查询作为工具接入其他 agent（MCP）
- 查看演示页观察 router、planner 与 researcher 的工作过程

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L6: An open-source **agentic RAG over Islamic sources** (the Quran with tafsir, and hadith). Other
> L13:  A question passes the guardrails (access limits, NeMo Guardrails, Presidio, a prompt-injection classifier), then a
> L30: - **Reusable three ways:** a Python library, an MCP server

## 星数曲线

```mermaid
xychart-beta
    title "RayenFekih/sanad-agentic-rag 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 6 --> 10
    line [7, 8, 9, 9]
```

2026-12-19 7 → 2026-12-26 9（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `aa414333287b` · [字段定义](../../DATASET.md)*
