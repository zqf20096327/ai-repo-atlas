# Luciole-Studio/Misaka-Agent

⭐ 257 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Luciole-Studio/Misaka-Agent) · 组织维护 · 中文 README

**面向人文社科研究的多智能体研究系统**

以'Last Order 协调者 + Sisters 专家'的多智能体架构组织研究流程：问题拆解为有向无环图的研究分支，各 Sister 携带专属技能与模型在独立会话中检索阅读，红队审查结论并做症候式阅读，最终产出引用可溯源到页码与字符偏移的研究文章。项目文件夹本身是 git 仓库，计划、任务卡、各版本结论以 Markdown 保存，提交需经用户审阅。每个节点经计划、卡片、结论、红队评审等七个阶段，计划须用户批准后方可执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- DAG 研究图：每个分支独立节点，收敛线在交汇处对质整合
- 分层技能加载：系统提示仅列名称与摘要，需要时才读全文
- 引用溯源到页码与字符偏移，过程文件为可审计的 Markdown/git 历史
- 覆盖表标记研究空白，问题可被'消解'作为合法结论

## 适用场景

- 对一个人文社科问题展开多层次替代路径的文献研究
- 需要每条结论可回溯到原始出处页码的研究写作
- 以红队与分歧评审机制审查研究结论的盲点

## 场景标签

`Agent 框架` `多智能体` `RAG` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Pairing a DAG with symptomatic reading to unearth plural narratives: an AI agent architecture built for the humanit
> L23: Break the question down with **Last Order**, the coordinator, and refine the research plan; send
> L97: `/research` is the core of MISAKA. A run takes one question and explores the different ways it

## 星数曲线

```mermaid
xychart-beta
    title "Luciole-Studio/Misaka-Agent 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24"]
    y-axis "stars" 256 --> 270
    line [261, 262, 265, 266, 268, 269, 262, 261, 257, 257]
```

2026-11-25 261 → 2026-12-24 257（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `4503df823bf3` · [字段定义](../../DATASET.md)*
