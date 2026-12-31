# Gloriaameng/Awesome-Agent-Harness

⭐ 474 · Python · CC-BY-4.0 · 推送 2026-12-27 · [GitHub](https://github.com/Gloriaameng/Awesome-Agent-Harness) · 个人维护 · 中文 README

**LLM Agent 运行时层的首份综述：定义、框架与 34 系统证据库**

这是一篇关于 LLM agent harness（模型外围运行时治理层）的学术论文官方仓库。论文提出 ETCSLV 分析框架（执行、工具、上下文、状态、生命周期、评估六个治理函数），梳理从测试 harness、RL 环境到 agent 运行时的历史脉络，以证据编码矩阵比较 34 个系统，并收录 168 篇文献与 30 条基准评测条目。仓库作为论文的证据索引持续维护，提供 Preprints.org v4 预印本与 BibTeX 引用，README 按论文论证顺序组织为概念框架、历史演化、系统版图、评估版图与研究文献库五个部分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ETCSLV 六函数分析框架：模型–harness–环境的联合分析单元
- 34 个系统的证据编码组件矩阵与 4 个锚定案例（Claude Code、Codex、DeepSeek Harness、OpenClaw）
- 168 篇文献按工程问题组织的研究文献库
- 30 条直接针对 harness 的基准与评估条目

## 适用场景

- 为 agent 运行时研究寻找概念框架与系统对比证据
- 设计或评估 agent harness 时查阅相关基准与文献
- 了解 harness 层从测试框架到持久化运行时的演化脉络

## 场景标签

`精选清单` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L22: This is the official repository for **_Agent Harness for Large Language Model Agents: A Survey_**. The paper is the
> L47: 2. **A shared architectural lens.** **ETCSLV** organizes recurring harness functions into execution, tools, context
> L70: |What evidence supports each engineering problem?|5. Research Library|168 papers, specifications, architecture note

## 星数曲线

```mermaid
xychart-beta
    title "Gloriaameng/Awesome-Agent-Harness 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 457 --> 475
    line [458, 459, 460, 461, 462, 463, 465, 466, 469, 470, 471, 470, 471, 472, 473, 474, 474]
```

2026-12-02 458 → 2026-12-31 474（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `601de04a78e8` · [字段定义](../../DATASET.md)*
