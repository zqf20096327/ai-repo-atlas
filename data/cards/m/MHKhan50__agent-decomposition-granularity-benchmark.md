# MHKhan50/agent-decomposition-granularity-benchmark

⭐ 10 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/MHKhan50/agent-decomposition-granularity-benchmark) · 个人维护

**研究本地小模型填诊所表单时任务拆分粒度影响的基准**

ADGB 由两部分组成：一个受控合成模拟器，以及一次在本地小模型上运行的真实实验，比较把 8 字段诊所表单拆成 1、2、4 或 8 次子调用对字段准确率、整表正确率与成本的影响，并区分英语与罗马乌尔都语笔记、独立字段与链式依赖字段。实验用 Ollama 运行 llama3.1:8b 与 qwen2.5:3b，共 1,920 次调用，报告 95% bootstrap 置信区间；提供可断点续跑的 runner、离线测试、分析脚本与图表输出，附 Kaggle/Hugging Face 数据集与 Zenodo 归档。README 声明样本量小、发现不必然推广到真实诊所笔记。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 比较 1/2/4/8 次子调用对准确率与成本的影响
- 支持英语与罗马乌尔都语双语笔记，含独立与链式字段依赖两种设计
- runner 可断点续跑，测试离线运行（脚本化假模型）
- 另含纯标准库合成模拟器，不调用模型

## 适用场景

- 研究 agent 任务分解粒度对本地小模型表现的影响
- 复现或扩展多语言（罗马乌尔都语）信息抽取基准
- 分析链式依赖字段拆分后错误传播的方式

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: How finely should an agent split a task before delegating it? ADGB studies this choice in two parts: a controlled si
> L17: |Models (Ollama)|`llama3.1:8b`, `qwen2.5:3b`|
> L39: Needs Python 3.9 or later and Ollama with the two models pulled.

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/agent-decomposition-granularity-benchmark 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `fec2f7dc3820` · [字段定义](../../DATASET.md)*
