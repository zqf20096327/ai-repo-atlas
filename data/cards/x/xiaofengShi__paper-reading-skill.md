# xiaofengShi/paper-reading-skill

⭐ 36 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/xiaofengShi/paper-reading-skill) · [官网](https://xiaofengshi.github.io/paper-reading-skill/) · 个人维护 · 中文 README

**给 AI agent 用的论文精读技能：生成单一离线 HTML 精读文档**

一个可安装在 Codex 等 agent 上的技能，提供 Brief 与 Deep 两种阅读模式：前者聚焦问题、主路径、关键机制与决定性证据，后者对论文各实质章节与附录做逐步技术重构。产出为一个离线可读 HTML 与 Markdown 审计源，包含全文地图、方法路径、机制特写、实验图谱、综合理解检查五层，并要求图表与数字对照原文核验。默认面向有领域基础的新读者；技能本身免费，无需单独 API key，但沿用 agent 自身的模型计费。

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

- Brief/Deep 双模式阅读，输出单一离线 HTML 与 Markdown 审计源
- 基于 Keshav 三遍读法、概念图方法与来源忠实性检查的三重核验流程
- 已发布 89 篇精读，含 LoRA、DPO、ResNet 等中英文示例画廊
- 五层产出结构：全文地图、方法路径、机制特写、实验图谱、综合

## 适用场景

- 让 agent 为一篇 arXiv 论文生成可核验来源的离线精读文档
- 跨学科读者按自述背景获得带前置知识桥接的论文讲解
- 研究组批量整理论文的方法、公式与实验证据图谱

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L2:  Read it. Trace it. Explain it. Choose Brief Reading for a focused explanation or Deep Reading for full technical re
> L26: Expect `paper-readings/lora/reading.html` and its Markdown audit source after the agent completes the reading. The 
> L49: The gallery includes **Brief Reading** and **Deep Reading**, with the mode and language shown on every entry. Start

## 星数曲线

```mermaid
xychart-beta
    title "xiaofengShi/paper-reading-skill 星数(近 13 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2027-01-01"]
    y-axis "stars" 16 --> 37
    line [17, 18, 19, 23, 24, 26, 28, 29, 32, 34, 35, 36, 36]
```

2026-12-05 17 → 2027-01-01 36（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `80c74fa869cb` · [字段定义](../../DATASET.md)*
