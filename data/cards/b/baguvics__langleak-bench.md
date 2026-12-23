# baguvics/langleak-bench

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/baguvics/langleak-bench) · [官网](https://baguvics.github.io/langleak-bench/) · 个人维护 · 中文 README

**LLM 多语言回答语言混杂（中文/英文混入）评测基准**

一个测量 LLM 回答中语言混杂现象（language confusion/code-switching）的基准工具：针对用俄语、德语等 15 种语言回答时混入中文字符或英文单词的情况进行计数与评分。提供 90 个提示词、控制组、检测器与统计脚本，一条命令对接任意 OpenAI 兼容服务器，输出逐条答案、summary.json 与可提交排行榜的行；所有原始答案公开，行提交经 Hugging Face 数据集 PR 完成。通过 uvx 或 pip 安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令评测任意 OpenAI 兼容服务器（llama.cpp/vLLM/Ollama/LM Studio）
- 90 个提示词覆盖 15 种语言，含控制组与配对种子，分层 quick/ranked/full
- 检测器输出 CJK/英文/粘合词等多列计数，逐条答案与完整报告公开
- 提交行经 Hugging Face 数据集 PR 进入排行榜，含自报机制说明

## 适用场景

- 评测本地部署模型在俄语/德语等回答中混入中文或英文的频率
- 比较不同量化、采样参数对语言混杂的影响
- 为多语言模型提交排行榜数据行

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: Measures how often a model that answers in Russian, Greek or Thai drops Chinese characters or English words into
> L154: The repository holds 90 prompts in 15 languages, controls that have to keep working (code, requested translations,
> L155: names, tool calls), one detector with its rules written down, paired seeds, the statistics and the table scripts,

## 星数曲线

```mermaid
xychart-beta
    title "baguvics/langleak-bench 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-20", "2026-12-23"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-13 3 → 2026-12-23 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `267ef727f7d3` · [字段定义](../../DATASET.md)*
