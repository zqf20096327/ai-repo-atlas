# xiaofengShi/paper-reading-skill

⭐ 34 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/xiaofengShi/paper-reading-skill) · [官网](https://xiaofengshi.github.io/paper-reading-skill/) · 个人维护 · 中文 README

**让 coding agent 生成带溯源的论文精读离线 HTML 的技能**

一个供 Codex、Claude Code 等编程 agent 加载的 paper-reading 技能：提供 Brief/Deep 两种阅读模式，agent 按三遍阅读法（Keshav）、概念图方法与来源保真检查流程读论文，产出单一离线 HTML（全篇地图、方法路径、机制特写、实验图谱、综合）及 Markdown 审计源。已发布 83 篇画廊样例，支持中文/英文输出。安装依赖 Node.js 20+，免费，无需单独 API key，但沿用宿主 agent 的模型访问与计费。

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

- Brief/Deep 两种模式：聚焦讲解或全篇技术重建（含推导与附录）
- 输出单文件离线 HTML + Markdown 审计源，来源位置可核验
- 三重保真检查：三遍阅读法、概念图关系标注、对照原文校验图表数字
- 画廊已发布 83 篇中英文精读，含 LoRA、DPO、ResNet 等

## 适用场景

- 让 Codex/Claude Code 精读一篇 arXiv 论文并生成可分享的讲解页面
- 跨学科读者按指定背景获得带公式与实验图谱的论文重建
- 教研场景中检验讲解与原文证据的对应关系

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L2:  Read it. Trace it. Explain it. Choose Brief Reading for a focused explanation or Deep Reading for full technical re
> L26: Expect `paper-readings/lora/reading.html` and its Markdown audit source after the agent completes the reading. The 
> L49: The gallery includes **Brief Reading** and **Deep Reading**, with the mode and language shown on every entry. Start

## 星数曲线

```mermaid
xychart-beta
    title "xiaofengShi/paper-reading-skill 星数(近 10 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 16 --> 35
    line [17, 18, 19, 23, 24, 26, 28, 29, 32, 34]
```

2026-12-05 17 → 2026-12-24 34（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cb1e206d74b5` · [字段定义](../../DATASET.md)*
