# Ryenhails/NanoVDR

⭐ 10 · Python · MIT · 推送 2026-11-09 · [GitHub](https://github.com/Ryenhails/NanoVDR) · [官网](https://ryenhails.github.io/NanoVDR/) · 个人维护

**为视觉文档检索提供小型编码器的蒸馏模型库**

从冻结的 VLM 检索器（2B-8B）蒸馏出小型查询/文档编码器，将文本查询与文档图像嵌入对齐到同一空间，检索时无需 OCR。提供三个模型族：NanoVDR-Q（单向量查询塔）、NanoVDR-D（文档塔）、ColNanoVDR-Q（多向量 late-interaction）；训练无需相关性标注或负采样，仅用教师缓存目标做差异损失。附带缓存、训练与评估工具（nanovdr-eval），checkpoint 以 sentence-transformers 形式从 Hugging Face Hub 加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无标注蒸馏：仅用教师缓存嵌入做差异损失，无负采样
- NanoVDR-Q 为 69-151M 文本编码器，51 ms 单 CPU 线程响应查询
- ColNanoVDR-Q 输出向量集，以 MaxSim 对既有多向量页索引评分
- nanovdr-eval 统一评估 12 个已发布检索器及教师模型

## 适用场景

- 为视觉文档 RAG 索引加速查询侧编码
- 在无 OCR 条件下检索文档图像
- 在 CPU 环境部署低延迟检索查询服务
- 复现并对比 VDR 检索器的质量与部署成本指标

## 场景标签

`RAG` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L3:  Small retrievers for visual documents, trained by aligning directly to a frozen VLM's embedding space
> L32: **NanoVDR** trains a small student to put it there. A frozen VLM teacher encodes
> L58: **NanoVDR-Q** is the main line and what the NanoVDR paper is about: a 69-151M

## 星数曲线

```mermaid
xychart-beta
    title "Ryenhails/NanoVDR 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `4f8e78782d44` · [字段定义](../../DATASET.md)*
