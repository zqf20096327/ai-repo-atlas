# romantech/syntax-analyzer

⭐ 17 · TypeScript · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/romantech/syntax-analyzer) · [官网](https://syntax-analyzer.romantech.net) · 个人维护

**面向英语学习者的 AI 英语句法分析与编辑 Web 应用**

Web 应用，自动分析英文句子的句法结构（主语、动词、宾语等句子成分与短语/从句层级），并提供翻译、词义、美式 IPA 发音符号与语法解说，同时支持对分析结果手动编辑打标签，以及按主题生成英文例句。前端为 React/TypeScript，后端为 Express，句法分析通过 OpenAI 与 LangChain 实现，Redis 用于单次使用量预约与缓存；分析失败时回滚已预约的使用量。句法树基于 token 索引的段树结构，打标签有禁止重复与禁止部分重叠两条约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 句子成分与短语/从句层级的可视化句法分析
- 分析结果可手动编辑，附标签重叠/重复约束以保持树结构
- 翻译、词义、IPA 发音符号与语法解说一并输出
- Redis 预约使用量并在分析失败时回滚

## 适用场景

- 拆解英文长难句的成分与层级结构
- 学习句子的翻译、关键词义与美式发音
- 手动修正句法标注或生成主题例句练习

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: Syntax Analyzer는 영어 문장의 구문을 자동으로 분석하고 분석 결과를 직접 편집할 수 있는 웹 앱입니다.
> L19: - **구문 분석**: 주어, 동사, 목적어 등 문장 성분과 구·절의 구조를 시각적으로 보여줍니다.
> L39: - **Syntax Analysis**: OpenAI / LangChain

## 星数曲线

```mermaid
xychart-beta
    title "romantech/syntax-analyzer 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-29"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-11-30 16 → 2026-12-29 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5d82dab31628` · [字段定义](../../DATASET.md)*
