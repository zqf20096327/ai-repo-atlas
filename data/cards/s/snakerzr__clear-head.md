# snakerzr/clear-head

⭐ 5 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/snakerzr/clear-head) · [官网](https://pypi.org/project/clear-head/) · 个人维护

**面向开发者的 CBT 心理技巧 Python 库：文本入，Pydantic 模型出**

将循证心理技巧（认知行为疗法相关）封装为统一契约的轻量 Python 库：输入文本，返回经校验的 Pydantic 结构化输出。每项技巧附带 prompt、输出 schema 与可读可改的证据卡（标明已支持与未验证内容）。运行时依赖为 openai 与 pydantic，可搭配云端或本地 LLM 调用。当前收录 Thought Record、Evidence for/against、Diagnosis of Thought、Cognitive Reframing 四项技巧，附合成冒烟测试数据与可下载外部数据集。README 明确声明其产出为草稿分析而非临床诊断或危机评估。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一契约：文本输入，输出经校验的 Pydantic 模型
- 每项技巧附带可读可修改的 prompt、schema 与证据卡
- 四项 CBT 技巧：thought record、evidence、DoT 失智码、reframing
- 附合成冒烟测试数据集与外部数据集加载

## 适用场景

- 在我的应用里对用户文本做自动思维与情绪的结构化抽取
- 基于 DoT prompting 做认知失智码检测的 NLP 实验
- 按自己的场景调整 prompt 与 schema 定制心理技巧流程

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Clear Head** (`clear-head`) is a lightweight library: a collection of psychological techniques with one contract 
> L69: - **Thought Record** (`clear_head.cbt.thought_record` → `ThoughtRecordResult`) — situation, thought, and emotion fr

## 星数曲线

```mermaid
xychart-beta
    title "snakerzr/clear-head 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-30 5 → 2027-01-01 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b429b725d6c6` · [字段定义](../../DATASET.md)*
