# scality/shad

⭐ 142 · Jupyter Notebook · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/scality/shad) · [官网](https://scality.github.io/shad/) · 组织维护

**为时序异常检测研究者提供含根因标注的基准数据集**

SHAD 是一个时序异常检测、解释与可解释性端到端基准：来自 Scality RING 分布式对象存储系统的 215 条真实世界、171 维时序，在 S3 工作负载下注入磁盘/服务器/存储节点故障并逐维标注。每个序列带顶层标签（TSB-AD 兼容）、逐维根因标签和含文本说明的结构化 XML 注释。提供 Python 加载器（numpy+pandas）、交互式数据浏览器、以及三项任务的基线（18 个检测器、维度归因、5 个冻结 LLM 问卷）。AGPL-3.0 许可，要求 Python 3.9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 215 条真实系统时序，171 维，含逐维根因标签与 XML 语义注释
- 评估检测→解释→解释三阶段完整流水线
- 提供 18 个检测器与 5 个冻结 LLM 的基线结果
- 提供 shad Python 加载器与交互式数据浏览器

## 适用场景

- 为时序异常检测方法在真实故障数据上评测
- 训练和评估根因维度归因模型
- 测试 LLM 对异常事件的可解释性问答能力

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: **SHAD** (**S**cality **H**igh-dimensional **A**nomaly **D**etection benchmark) is a fully annotated benchmark of
> L23: explanation in a structured XML annotation). It is the first benchmark that evaluates a complete pipeline:
> L34: - 🧪 **Baselines for the three tasks** - 18 detectors (VUS-PR), dimension attribution (NDCG) and 5 frozen LLMs on an

## 星数曲线

```mermaid
xychart-beta
    title "scality/shad 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 56 --> 149
    line [63, 135, 139, 141, 142, 142]
```

2026-12-03 63 → 2026-12-11 142（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `b3b6d4d63c38` · [字段定义](../../DATASET.md)*
