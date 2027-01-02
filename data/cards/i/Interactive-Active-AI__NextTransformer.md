# Interactive-Active-AI/NextTransformer

⭐ 535 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Interactive-Active-AI/NextTransformer) · [官网](https://interactive-active-ai.github.io/NextTransformer/) · 组织维护 · 中文 README

**为研究者构建并对比新一代 Transformer/LLM 架构的开源框架**

提供 PyTorch 与 Hugging Face Transformers 双 API 的统一架构库（0.2.0 含 65 个 Dense/MoE 方法），并附带 compute-matched 基准协议：所有模型在相同数据、token 预算与理论 FLOPs 下训练并按 checkpoint 评估，结果为可审计的文件记录。面向语言模型架构研究者与工程师，支持 agent 通过 Arena（含 MCP 工具与计费算力）在相同规则下自主研究新架构。训练需要 NVIDIA GPU，全量数据约 600 GB；pip 安装可在 CPU 上初始化小模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 API 覆盖 65 种 Dense/MoE 方法，PyTorch 与 HF Transformers 同 ID
- compute-matched 协议：同一数据与 ±1% 训练算力对齐，结果可审计
- Arena v2 支持 agent 经 MCP 工具在相同规则下自主做架构研究
- 附 observatory：学习曲线、排行榜、模型图谱与 model cards

## 适用场景

- 在自己的模型中复用 HC、mHC、AttnRes 等残差与注意力组件
- 按统一协议公平对比不同语言模型架构的训练效果
- 让 AI agent 在固定算力预算下自主探索新架构
- 在 HF Hub 上查询与下载已评估的模型权重

## 场景标签

`模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  The comprehensive, cutting-edge open-source framework, benchmark and auto-research platform for next-generation Tra
> L46: Many architectures, one framework: attention, sparse, linear, looped, residual and hybrid models such as GQA, NSA, 
> L81: NextTransformer 0.2.0 on PyPI includes **65 methods**

## 星数曲线

```mermaid
xychart-beta
    title "Interactive-Active-AI/NextTransformer 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 513 --> 533
    line [514, 516, 515, 516, 515, 519, 520, 522, 523, 518, 526, 525, 523, 526, 527, 528, 529, 530, 532, 532]
```

2026-12-04 514 → 2027-01-02 532（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c0fa40767a68` · [字段定义](../../DATASET.md)*
