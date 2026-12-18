# xiaofengShi/paper-reading-skill

⭐ 26 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/xiaofengShi/paper-reading-skill) · [官网](https://xiaofengshi.github.io/paper-reading-skill/) · 个人维护 · 中文 README

**让 Agent 生成带溯源的论文精读离线 HTML 的技能**

一个面向 Codex/Kimi Code/Claude Code 等 agent 的论文阅读技能：对给定 arXiv 论文产出单一离线 HTML 图谱，覆盖全文地图、方法路径、公式机制、实验图谱与综合结论，并附 Markdown 审计源。分 Brief（聚焦解释）与 Deep（逐节技术重建）两种模式，方法上采用三遍阅读法与概念图设计，要求图表、公式、数字与原文核对。输出默认面向有领域基础的研究者；渲染器需 Node.js 20+，agent 需能访问完整论文，无独立 API key（走 agent 自身的模型通道）。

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

- Brief/Deep 两种阅读模式，均产出离线 HTML 与 Markdown 审计源
- 三遍阅读法+概念图+来源保真核对的三重质检流程
- 已发布 44 篇读解的示例画廊，含中文 Deep Reading 实例
- npm skills CLI 一条命令安装，doctor 自检渲染管线

## 适用场景

- 让 agent 帮我精读一篇 arXiv 论文并生成可离线分享的讲解页
- 按我的背景（如懂基础网络但不懂 LoRA）定制解释深度
- 检查论文图表公式与原文是否一致的可溯源阅读

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L2:  Read it. Trace it. Explain it. Choose Brief Reading for a focused explanation or Deep Reading for full technical re
> L26: Expect `paper-readings/lora/reading.html` and its Markdown audit source after the agent completes the reading. The 
> L103: |Codex|`~/.agents/skills/paper-reading`|`$paper-reading`|

## 星数曲线

```mermaid
xychart-beta
    title "xiaofengShi/paper-reading-skill 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18"]
    y-axis "stars" 16 --> 25
    line [17, 18, 19, 23, 24, 24]
```

2026-12-05 17 → 2026-12-18 24（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f04cd1712968` · [字段定义](../../DATASET.md)*
