# vitornegromonte/bee-judgy

⭐ 6 · Python · 推送 2026-12-18 · [GitHub](https://github.com/vitornegromonte/bee-judgy) · 个人维护

**面向选拔流程的配置驱动 LLM 评审流水线**

从 CSV 读取候选人，先运行确定性资格规则（无需模型），再按加权 Markdown 评分细则让 LLM 逐条打分，聚合为可审计的排序与选拔结果。全部流程相关配置集中在一个 TOML 文件，评估新流程无需改 Python 代码。内置防注入的 HTML 转义、盲评字段控制、内容寻址缓存与重试机制；基于 LangGraph 构建并行评估图，报告输出 CSV/Markdown/JSON 并附带哈希与模型元数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性资格门在模型调用前运行，可阻止或扣分
- 仅配置中列出的 profile 字段进入提示词，HTML 转义防注入
- 基于 LangGraph 的按候选人/按准则并行评估，单一并发上限
- 结果内容寻址缓存，报告附 rubric 哈希、config 哈希与模型元数据

## 适用场景

- 招聘/招生等选拔流程中用 LLM 按评分细则批量评审候选人
- 需要盲评机制屏蔽姓名、学校等身份信息的评审场景
- 需要可复现、可审计的评分记录与选拔决策留痕
- 通过 top_k/阈值/配额或自定义 Python 钩子控制录取决策

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L10: extracts ontologies from candidate files, asks an LLM to score each candidate
> L56: The graph is built with LangGraph:

## 星数曲线

```mermaid
xychart-beta
    title "vitornegromonte/bee-judgy 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-24", "2026-12-26"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-18 5 → 2026-12-26 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `97c7f505bfd8` · [字段定义](../../DATASET.md)*
