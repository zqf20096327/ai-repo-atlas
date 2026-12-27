# SergiuDeveloper/OpenAristotle

⭐ 21 · Prolog · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/SergiuDeveloper/OpenAristotle) · [官网](https://open-aristotle.com) · 个人维护

**为 AI agent 提供可验证符号推理的知识库与 Prolog 问答服务**

从 Wikipedia 文章中由语言模型抽取逻辑事实构建开放知识库，推理由 SWI-Prolog 引擎完成而非模型本身，支持跨文章多跳链式查询、类继承、计数比较与否定排除，每个答案可追溯到具体文章版本。以免费 API、MCP 服务器（已收录官方 MCP Registry）和 SPARQL 端点提供访问，知识库发布在 Hugging Face。事实由 AI 抽取、多数未经人工复核，项目声明不构成医疗或法律建议，仅限研究用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 答案由 SWI-Prolog 从事实与规则推导，查询只读且沙箱化、限时限内存
- 每个事实带 id 与来源，答案可追溯到 Wikipedia 具体修订版本
- 提供免费 API、MCP 服务器与 SPARQL 端点，知识库发布于 Hugging Face
- 每次合并贡献事实时自动运行 well-formed 校验

## 适用场景

- 让 AI assistant 通过 MCP 查询可溯源的医学事实
- 对药物禁忌、相互作用做可解释的多跳推理查询
- 研究神经符号问答与事实抽取的形式化方法

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L39: down what they say as logical facts; a logic engine, not the AI, works out the answers, including **multi-hop** que
> L43: A knowledge base stores facts. OpenAristotle also **reasons** over them with a logic engine (SWI-Prolog), so it ans
> L82: - **For agents too.** Through the MCP server, an AI assistant can look things up and reason over facts it can cite.

## 星数曲线

```mermaid
xychart-beta
    title "SergiuDeveloper/OpenAristotle 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 10 --> 22
    line [11, 13, 14, 15, 16, 17, 18, 20, 21, 21]
```

2026-12-10 11 → 2026-12-27 21（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `3470ee3ecff8` · [字段定义](../../DATASET.md)*
