# xiaofengShi/paper-reading-skill

⭐ 35 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/xiaofengShi/paper-reading-skill) · [官网](https://xiaofengshi.github.io/paper-reading-skill/) · 个人维护 · 中文 README

**面向研究者的 agent 论文精读技能：生成可溯源的单文件 HTML 讲解**

一个供 Codex 等 agent 加载的论文阅读技能，提供 Brief/Deep 两种模式：Brief 输出问题、方法路径、关键机制与证据的聚焦讲解，Deep 做逐节技术重建（推导、实验与附录）。交付物为一个离线可读的 HTML 与 Markdown 审计源，图示、公式与证据须对照原文核验。方法上组合 Keshav 三遍读法、概念图方法与图表忠实性检查。安装依赖 Node.js 20+，免费且不需要单独 API key，但模型访问费用按所用 agent 计。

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
- 三重检查法：三遍读法起草/跟进/重建、概念图关系标注、图表与原文忠实性核对
- 含 87 篇已发布精读的画廊，覆盖 ResNet、LoRA、DPO 等论文
- 通过 npx skills add 安装，免费且无需单独 API key

## 适用场景

- 让 agent 生成一篇 arXiv 论文的可核对讲解页面
- 按指定背景调整先修桥接，为自己精读新领域论文
- 对方法与附录做逐节技术重建与推导复现

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L2:  Read it. Trace it. Explain it. Choose Brief Reading for a focused explanation or Deep Reading for full technical re
> L26: Expect `paper-readings/lora/reading.html` and its Markdown audit source after the agent completes the reading. The 
> L85: 1. **Can we reconstruct the paper before explaining it** Keshav's three-pass approach moves from an overview to the

## 星数曲线

```mermaid
xychart-beta
    title "xiaofengShi/paper-reading-skill 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 16 --> 36
    line [17, 18, 19, 23, 24, 26, 28, 29, 32, 34, 35]
```

2026-12-05 17 → 2026-12-26 35（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `577087ff938e` · [字段定义](../../DATASET.md)*
