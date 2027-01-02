# Luciole-Studio/Misaka-Agent

⭐ 259 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/Luciole-Studio/Misaka-Agent) · 组织维护 · 中文 README

**面向人文社科研究者的多智能体研究系统，产出可溯源研究报告**

以协调者 Last Order 与多名专家 Sister 组成的多智能体架构运行研究任务：将问题分解为有向无环研究图，各分支由专家检索与阅读，红队审查结论，最终在项目文件夹生成带引用的研究文章，引用可追溯到页码与字符偏移。过程以 Markdown 与 git 仓库形式留存，计划执行需用户批准，支持桌面 GUI 与 CLI 两种形态，运行依赖 uv/git/ripgrep/fd/poppler 及模型 API 访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- DAG 式多分支研究图，收敛线条相遇即整合或精确陈述分歧
- 分层技能加载机制：专家描述常驻，全文按需读取
- 引用可追溯至页码与字符偏移，过程以 git 仓库留存
- 支持 Claude/GPT/Gemini 或本地模型作为专家模型

## 适用场景

- 对一个人文社科研究问题展开多分支文献调研并成文
- 让红队审查研究结论中被忽略的替代路径
- 需要每条结论可回溯到原始页面证据的研究写作

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Pairing a DAG with symptomatic reading to unearth plural narratives: an AI agent architecture built for the humanit
> L27: the final report arrives in your project folder as a research article, every citation traceable.
> L97: `/research` is the core of MISAKA. A run takes one question and explores the different ways it

## 星数曲线

```mermaid
xychart-beta
    title "Luciole-Studio/Misaka-Agent 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 256 --> 270
    line [265, 266, 268, 269, 262, 261, 257, 258, 259, 259]
```

2026-12-04 265 → 2027-01-02 259（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `76aaf6d86aba` · [字段定义](../../DATASET.md)*
