# xiaofengShi/paper-reading-skill

⭐ 34 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/xiaofengShi/paper-reading-skill) · [官网](https://xiaofengshi.github.io/paper-reading-skill/) · 个人维护 · 中文 README

**给 AI agent 用的论文精读技能：产出单文件 HTML 讲解图谱**

一个安装到 Codex/Claude Code 等 agent 的论文阅读技能：对指定 arXiv 论文生成 Brief（聚焦讲解）或 Deep（全文技术重建）两种深度的离线 HTML，覆盖问题、机制、公式、图表与实验证据，并附 Markdown 审计源文件。方法上采用三遍阅读、概念图与来源忠实性校验三项检查。技能本身免费且无需单独 API key，使用 agent 已有的模型访问与计费。已有 86 篇已发布阅读画廊。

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

- Brief/Deep 两种阅读模式，均输出离线 HTML 与 Markdown 审计源
- 三重检查机制：三遍阅读法、概念图方法、图与公式对源文的忠实性校验
- 通过 npx skills add 一条命令安装，npm ci 与 doctor 检查环境
- 包含 86 篇已发布阅读的画廊与重建验证记录

## 适用场景

- 让 agent 帮我精读一篇 arXiv 论文并生成可离线查阅的讲解
- 为有领域基础但初次接触某论文的研究者提供机制级解读
- 需要每条解释都能回溯到论文原文出处时做证据核查

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L2:  Read it. Trace it. Explain it. Choose Brief Reading for a focused explanation or Deep Reading for full technical re
> L12: npx --yes skills add xiaofengShi/paper-reading-skill --skill paper-reading --agent codex --copy --yes
> L26: Expect `paper-readings/lora/reading.html` and its Markdown audit source after the agent completes the reading. The 

## 星数曲线

```mermaid
xychart-beta
    title "xiaofengShi/paper-reading-skill 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 16 --> 35
    line [17, 18, 19, 23, 24, 26, 28, 29, 32, 34, 34]
```

2026-12-05 17 → 2026-12-25 34（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e3db53a72ac8` · [字段定义](../../DATASET.md)*
