# mbzuai-nlp/finchain

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/mbzuai-nlp/finchain) · [官网](https://mbzuai-nlp.github.io/finchain/) · 组织维护

**面向 LLM 的可验证金融思维链符号化基准**

FinChain 通过 Python 模板从同一输入生成金融问题与带步骤的参考解答，覆盖 12 个金融领域 58 个主题、290 个模板与 2,900 个问题；ChainEval 评测器读取模型响应的 JSONL 文件，将模型回答与参考步骤对齐，输出最终答案匹配、步骤精确率/召回率、DTW、ROUGE 与 BERTScore。评测启动时需下载 MiniLM 与 Longformer 权重，可仅用 CPU 运行；评测器对中间数值的容差与论文设置存在差异。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 290 个模板、2,900 个问题的可再生成基准（模板 + 种子）
- ChainEval 逐步对齐模型解答与参考计算过程并评分
- 评测器仅依赖 Python 标准库之外的常见 ML 库，可在 CPU 上运行
- 论文结果含 25 个模型在全部问题上的评测数据

## 适用场景

- 评测 LLM 在金融计算推理任务上的中间步骤正确性
- 从模板与种子生成新的金融推理测试题
- 按领域、主题、难度维度细分分析模型表现

## 场景标签

`模型评测` `金融量化` · 领域:评测与运维

## 证据(README 行号)

> L5: **A Symbolic Benchmark for Verifiable Chain-of-Thought Financial Reasoning**
> L48: The benchmark spans **58 topics in 12 financial domains**. Each topic has five templates (two basic, two intermedia
> L66: Run your model on the questions separately. The evaluator reads text responses from a JSONL file. It loads MiniLM (

## 星数曲线

```mermaid
xychart-beta
    title "mbzuai-nlp/finchain 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-18", "2026-12-24"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-25 31 → 2026-12-24 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `2a3ddd0b4b57` · [字段定义](../../DATASET.md)*
