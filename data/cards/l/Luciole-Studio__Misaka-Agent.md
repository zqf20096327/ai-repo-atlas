# Luciole-Studio/Misaka-Agent

⭐ 259 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Luciole-Studio/Misaka-Agent) · 组织维护

**面向人文社科研究的多智能体系统，产出可溯源研究文章**

由 Luciole Studio 开发的多智能体研究系统，以 DAG 组织研究分支：协调者 Last Order 分解问题、制定计划，专家 Sister 执行检索与阅读，红队对结论做审查与症状式阅读。引用可追溯到页面与字符偏移，项目以 git 仓库保存计划、任务卡、结论各版本等 Markdown 文件。提供桌面 GUI（预发布安装包）与 Python CLI（uv 安装），支持 Claude、GPT、Gemini 或本地模型；运行依赖 uv、git、ripgrep、fd、poppler 及模型 API 访问。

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

- 研究分支以有向无环图展开，收敛线索在交汇处整合或精确陈述分歧
- 引用追踪到页面与字符偏移，结论演化过程以 git 历史保存
- 红队审查结合 Althusser 症状式阅读，区分可修补疏漏与前提遮蔽的方向
- 桌面工作bench提供多窗格对比、引文溯源查看，支持随时进入任一 agent 窗格

## 适用场景

- 对人文社科问题做多路径文献研究与综述写作
- 需要每条结论可回溯到原始文献页码的引用核查
- 让红队审查暴露研究结论的隐含前提与盲区

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Pairing a DAG with symptomatic reading to unearth plural narratives: an AI agent architecture built for the humanit
> L97: `/research` is the core of MISAKA. A run takes one question and explores the different ways it
> L34:  A division of means and ends Each Sister brings her own specialty, skills and model (Claude, GPT, Gemini or a loca

## 星数曲线

```mermaid
xychart-beta
    title "Luciole-Studio/Misaka-Agent 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 256 --> 270
    line [262, 265, 266, 268, 269, 262, 261, 257, 258, 259, 259]
```

2026-12-02 262 → 2026-12-31 259（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `1a11e9ada8e5` · [字段定义](../../DATASET.md)*
