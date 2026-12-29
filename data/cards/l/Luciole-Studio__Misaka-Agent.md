# Luciole-Studio/Misaka-Agent

⭐ 258 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Luciole-Studio/Misaka-Agent) · 组织维护 · 中文 README

**面向人文社科研究的多智能体研究系统**

以协调者 Last Order 与多名专家 Sisters 组成的研究团队为核心：把研究问题拆解为 DAG 图上的分支节点，每个节点经历计划、任务卡、结论、红队评审等七阶段，最终产出引用可溯源到页码与字符偏移的研究文章。项目文件以 Markdown 与 git 仓库形式保存，计划需经用户批准才执行。提供桌面 GUI（预发布安装包，含捆绑 CLI 与 Python 运行时）与独立 CLI（uv 从源码安装），需 uv/git/ripgrep/fd/poppler 及模型 API 访问。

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

- DAG 图展开的多分支研究流程，每分支独立团队与红队
- 引用可溯源至页码与字符偏移，过程文件保留为 git 仓库
- 分层加载的技能机制（DESCRIBE.md/SOUL.md/SKILL.md）
- 覆盖表以空单元格声明研究缺口

## 适用场景

- 在人文社科领域对一个问题做多路径研究并产出文章
- 追溯研究报告每条引用到原文位置
- 用红队评审检验结论的隐含前提与缺口

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Pairing a DAG with symptomatic reading to unearth plural narratives: an AI agent architecture built for the humanit
> L23: Break the question down with **Last Order**, the coordinator, and refine the research plan; send
> L97: `/research` is the core of MISAKA. A run takes one question and explores the different ways it

## 星数曲线

```mermaid
xychart-beta
    title "Luciole-Studio/Misaka-Agent 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-28", "2026-12-29"]
    y-axis "stars" 256 --> 270
    line [261, 262, 265, 266, 268, 269, 262, 261, 257, 258, 258]
```

2026-11-30 261 → 2026-12-29 258（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `c0b7b4fbb1f6` · [字段定义](../../DATASET.md)*
