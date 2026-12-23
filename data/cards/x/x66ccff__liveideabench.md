# x66ccff/liveideabench

⭐ 43 · Jupyter Notebook · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/x66ccff/liveideabench) · [官网](https://liveideabench.com/) · 组织维护

**LLM 科学创意与想法生成能力的评测基准**

评估大模型在最少上下文下进行科学创意与想法生成能力的基准框架：给定关键词让指定模型生成科学想法并打分，指标包括 Fluency（生成想法的多样性与唯一性）与 Flexibility（跨学科覆盖度）。流程为 pip 安装依赖、初始化数据库、配置 OpenRouter 等至少一个 API key，通过 run.py 运行生成与评估，再经数据库导出脚本与分析 notebook 计算指标并绘图。v2 数据集（含 Clarity 维度）覆盖 41 个模型并发布于 Hugging Face，另有 CO2 排放估算 notebook。论文发表于 Nature Communications。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 最少上下文下的科学想法生成与评估流程（生成、打分、入库、导出）
- Fluency/Flexibility 指标计算脚本与可视化 notebook
- v2 数据集覆盖 41 个模型，发布于 Hugging Face，新增 Clarity 维度
- 附带 CO2 排放估算 notebook

## 适用场景

- 测评不同 LLM 的科学发散思维能力
- 对比模型在跨学科想法生成上的覆盖度
- 作为 AI4Science 想法生成研究的评测管线复现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L16: ### 🧠✨🎉 News (2026/2/22): Our paper has been accepted by Nature Communications!
> L41: pip install -r requirements.txt
> L73: python run.py --idea_model "openai/gpt-4o-mini"

## 星数曲线

```mermaid
xychart-beta
    title "x66ccff/liveideabench 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-07", "2026-12-19", "2026-12-23"]
    y-axis "stars" 39 --> 44
    line [40, 41, 42, 43, 43]
```

2026-11-24 40 → 2026-12-23 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c9c70800b8e2` · [字段定义](../../DATASET.md)*
