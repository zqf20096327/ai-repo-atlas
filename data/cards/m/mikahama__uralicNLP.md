# mikahama/uralicNLP

⭐ 101 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/mikahama/uralicNLP) · [官网](http://uralicnlp.com/) · 个人维护

**为乌拉尔及多种语言提供形态分析与词典查询的 NLP 库**

面向开发者与研究者的 Python NLP 库，支持芬兰语、斯科尔特萨米语、莫克沙语等乌拉尔语言及俄、英、德等非乌拉尔语言。核心能力包括词元化、完整形态学分析、形态生成、形态切分与消歧，基于 FST 与 Constraint Grammar（后者需另装 VISL CG-3）；另提供多语词典查询、CoNLL-U 树库解析、文本聚类、机器翻译与分词。模型需按语言下载，稳定版本构建。提供 ChatGPT 技能与 MCP 接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 词元化、形态分析、形态生成与切分（FST 驱动）
- 覆盖多种低资源/濒危语言（含萨米语支、莫克沙、乌德穆尔特等）
- 支持 Constraint Grammar 消歧与 CoNLL-U 树库解析
- 提供 ChatGPT 技能与 MCP 接入，并支持文本聚类与翻译

## 适用场景

- 对芬兰语或濒危乌拉尔语言文本做词元化与形态分析
- 从词元生成指定语法形式的词形
- 查询少数语言词汇的多语翻译
- 解析检索 UD CoNLL-U 格式的树库数据

## 场景标签

 · 领域:自然语言处理/语言学工具

## 证据(README 行号)

> L6: UralicNLP can produce **morphological analyses**, **generate morphological forms**, **lemmatize words** and **give l
> L36: Who said LLMs don't speak endangered languages? UralicNLP now supports MCP! Connect UralicNLP main functionality di

## 星数曲线

```mermaid
xychart-beta
    title "mikahama/uralicNLP 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-18", "2026-12-26"]
    y-axis "stars" 100 --> 103
    line [101, 102, 101, 101]
```

2026-11-27 101 → 2026-12-26 101（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `6309fb228774` · [字段定义](../../DATASET.md)*
