# xiaofengShi/paper-reading-skill

⭐ 35 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/xiaofengShi/paper-reading-skill) · [官网](https://xiaofengshi.github.io/paper-reading-skill/) · 个人维护 · 中文 README

**让 Agent 生成可视化、可溯源论文精读 HTML 的技能**

一个面向 Codex/Claude Code 等 agent 的技能包：用户给出 arXiv 论文链接，agent 按技能规则产出单个离线 HTML 与 Markdown 审计源，覆盖问题、方法路径、公式推导、实验图谱与综合解读。提供 Brief（重点讲解）与 Deep（全文技术重建）两种深度模式，采用 Keshav 三遍读法、概念图方法与来源保真校验三重检查。通过 npx skills 命令安装，技能本身免费、无需单独 API key，沿用 agent 自身的模型访问与计费，需 Node.js 20+。已发布 88 篇示例精读。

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

- Brief/Deep 两种阅读深度模式，输出离线 HTML + Markdown 审计源
- 三遍读法 + 概念图 + 来源保真校验的方法设计
- 88 篇已发布精读示例画廊（含中英文 Deep Reading）
- 自带 doctor 检查命令（npm run doctor）

## 适用场景

- 让 agent 为 arXiv 论文生成带公式推导与实验解读的精读文档
- 快速理解某篇论文的核心机制并核对其原文证据
- 为特定背景的读者定制前置知识桥接的论文讲解

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L2:  Read it. Trace it. Explain it. Choose Brief Reading for a focused explanation or Deep Reading for full technical re
> L9: **Already use Codex?** Run these in your project (Node.js 20+):
> L26: Expect `paper-readings/lora/reading.html` and its Markdown audit source after the agent completes the reading. The 

## 星数曲线

```mermaid
xychart-beta
    title "xiaofengShi/paper-reading-skill 星数(近 12 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 16 --> 36
    line [17, 18, 19, 23, 24, 26, 28, 29, 32, 34, 35, 35]
```

2026-12-05 17 → 2026-12-27 35（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `808f91c5bfa0` · [字段定义](../../DATASET.md)*
