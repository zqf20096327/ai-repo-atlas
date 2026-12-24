# rpatrik96/hallmark

⭐ 19 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/rpatrik96/hallmark) · [官网](https://rpatrik96.github.io/research-agora/benchmarks.html) · 个人维护

**ML 论文引用幻觉检测的基准数据集与评测框架**

面向 ML 论文引用幻觉检测工具的评测基准：提供 2,520 条公开标注条目（803 有效 / 1,263 幻觉）加 454 条隐藏集，按 3 个难度层级组织 14 种幻觉类型，每条含 DOI 解析、标题匹配、作者一致性等 6 项子测试。内置 19+ 个基线变体（DOI-only、LLM 基线、带工具调用的 agentic 基线、级联等），支持 --cache-path 缓存复现、Plackett-Luce 排名与时间分段污染检测；外部工具可通过 JSONL 预测文件接入评测。Python 3.10+，暂未发布 PyPI，需源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2,520 条公开标注条目，14 种幻觉类型分 3 个难度层级
- 每条含 6 项子测试（DOI/标题/作者/venue/字段完整性/跨库一致性）
- 内置 19+ 基线变体并支持自定义工具以 JSONL 接入评测
- SQLite-backed 缓存与时间分段支持可复现评测

## 适用场景

- 评测我自己写的引用核查工具的幻觉检出能力
- 对比不同 LLM 基线在引用幻觉检测上的表现
- 研究引用幻觉检测的污染与排名稳定性问题

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **HALL**ucination bench**MARK**: A benchmark for evaluating citation hallucination detection tools.
> L14: The NeurIPS 2025 incident---where 53 papers were found to contain fabricated citations that passed peer review---ex
> L25: - **2,520 annotated entries**: 803 valid + 1,263 hallucinated with ground truth across the public splits, plus a 45

## 星数曲线

```mermaid
xychart-beta
    title "rpatrik96/hallmark 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-15", "2026-12-18", "2026-12-24"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-25 17 → 2026-12-24 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `979ce179055f` · [字段定义](../../DATASET.md)*
