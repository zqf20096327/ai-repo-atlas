# tfatykhov/awesome-agent-memory

⭐ 27 · CC0-1.0 · 推送 2026-12-31 · [GitHub](https://github.com/tfatykhov/awesome-agent-memory) · 个人维护

**为构建 LLM Agent 记忆的研究者核查论文与代码的清单**

收录关于 LLM Agent 记忆的研究论文与实现代码，覆盖记忆写入、巩固、遗忘、多存储架构与检索机制等 16 个研究分区，共 246 条表格行。核心机制是声明核查：会议录用经官方 proceedings/DOI 确认才标注 ✅，作者自报指标标注 📄，未证实声明标注 ⚠️，论文映射到经 GitHub API 验证的代码实现。设有收录门槛：论文须同行评审、知名 workshop 或高引用预印本，代码须实现超越向量库 RAG 的记忆机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会议录用、自报数字、未证实声明分别用 ✅/📄/⚠️ 图例区分核查状态
- Paper → Code 映射经 GitHub API 验证存在性与许可证
- 246 行条目：16 个研究分区 161 行、实现表 76 行、相邻研究 9 行
- 收录规则要求代码实现超越向量库 RAG 的记忆机制

## 适用场景

- 为 Agent 记忆系统设计查找经核实的论文与代码实现
- 了解 agent memory 领域的研究版图与分类体系
- 评估自己记忆系统时寻找评测基准相关论文
- 按遗忘/巩固、隐私、安全等主题快速定位切入点

## 场景标签

`Agent 记忆` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L3: A curated list of research papers and code on **memory for LLM agents**: admission, consolidation, forgetting, typed
> L8: - **There is an inclusion bar.** Papers should be peer-reviewed, from reputable workshops, or highly cited preprints
> L20: At a glance: 246 table rows — 161 in 16 research sections, 76 in the implementation tables (13 of them Paper → Code

## 星数曲线

```mermaid
xychart-beta
    title "tfatykhov/awesome-agent-memory 星数(近 2 点)"
    x-axis ["2026-12-23", "2027-01-02"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-12-23 27 → 2027-01-02 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3f486cff3f1c` · [字段定义](../../DATASET.md)*
