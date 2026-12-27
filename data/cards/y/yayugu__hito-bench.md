# yayugu/hito-bench

⭐ 19 · TypeScript · 推送 2026-12-24 · [GitHub](https://github.com/yayugu/hito-bench) · [官网](https://yayugu.github.io/hito-bench/) · 个人维护

**对 LLM 日语表达自然度进行人工盲评的基准**

以人类官能评价（主观偏好）来评测 LLM 日语表达力与自然度的基准。因 LLM 难以察觉自身表达的不自然，作者采用盲评方式：隐藏模型名并随机排序，由人工在浏览器界面对回答逐一打分；仅 technical-translation 一题改用 LLM as Judge 评分。含生成回答、人工评分、LLM 评分、结果站点构建四条命令流程，模型经 benchmark.yaml 配置。评测结果为作者个人偏好，读者可自行运行得到自己的排名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人工盲评：隐藏模型名并对回答随机排序打分
- 仅 technical-translation 题目由 LLM as Judge 评分
- Bun 工具链：generate/serve/llm-judge/build:site 四步流程
- 模型按 OpenRouter Weekly 使用量等标准选取

## 适用场景

- 挑选日语表达自然、符合自己口味的模型
- 对本地开源权重模型的日语写作能力做人工评测
- 参考已有结果了解各模型日语文字表现差异

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: 人間が官能評価（＝好み）で判定するLLMのベンチマークです。
> L52: benchmark.yamlでモデルが設定できます
> L67: technical-translation だけは人間ではなく LLM（gpt-6.1-sol）が採点します。

## 星数曲线

```mermaid
xychart-beta
    title "yayugu/hito-bench 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 11 --> 20
    line [12, 15, 16, 19]
```

2026-12-24 12 → 2026-12-27 19（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0b7247206ff8` · [字段定义](../../DATASET.md)*
