# anas-zafar/LLM-Survey

⭐ 42 · 推送 2026-12-19 · [GitHub](https://github.com/anas-zafar/LLM-Survey) · [官网](https://www.techrxiv.org/doi/full/10.36227/techrxiv.23589741.v3) · 个人维护

**LLM 综述论文官方页：历史、架构、应用、局限与 C2D 框架**

该仓库配套论文《A Survey on Large Language Models》，内容覆盖 LLM 历史、架构、训练与后训练、RAG、函数调用与 MCP、代理系统与人类监督、评测，以及十个领域的应用与技术/安全/社会/环境局限。提出 capability-to-deployment（C2D）框架，将系统分层（基础模型至部署保障证据）与按风险划分的自治模式（X/A1–A4）关联。README 另含 88 个模型家族的参考清单（2019–2026）与从一手来源重建的基准对比表。预印本链接指向 TechRxiv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提出 capability-to-deployment（C2D）框架：六层分解 + 六种系统类型 + 风险依赖的自治模式
- 88 个模型家族参考清单（2019–2026），含检查点、论文、参数、上下文长度与许可
- 基准对比表仅从一手来源重建，配套基准溯源补充文件 S1
- 2026 年 12 月修订版新增后训练、对齐、agentic 系统、评测等章节

## 适用场景

- 查阅 LLM 领域的应用、挑战与局限的综述文献
- 参考 C2D 框架为部署场景选择自治模式与保障证据
- 检索模型家族的发布日期、上下文长度与许可信息

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: This repository accompanies our survey of large language models (LLMs). The survey covers the history, architecture,
> L9: - **Preprint:** https://www.techrxiv.org/doi/full/10.36227/techrxiv.23589741.v3 (earlier version)
> L123: A reference list of 88 model families from 2019 to 2026 with checkpoints, papers, sizes, context lengths and licen

## 星数曲线

```mermaid
xychart-beta
    title "anas-zafar/LLM-Survey 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-12-21 42 → 2026-12-23 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dff010433613` · [字段定义](../../DATASET.md)*
