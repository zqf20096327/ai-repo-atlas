# Inverx/Inverx-Lab

⭐ 442 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Inverx/Inverx-Lab) · 个人维护 · 中文 README

**个人 AI 安全研究仓库：分析工作区 Skill 与逆向思路笔记**

个人研究资料仓库，收录两类自写的 Agent Skill 与一篇思路笔记：Inverx Skill 用于限制 Agent 写入边界、按 tool.md 清单调工具、支持断点续接与「学习卡」输出；Subtext Skill 让 Agent 揣摩潜台词直接执行任务；Let-Model-Do.md 整理大模型拒答机制的对比实验与思路。附实验演示视频归档与社区原帖链接，MIT 许可，内容以 Markdown 文件形式直接取用，无安装流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Inverx Skill：目录写入边界约束、工具清单复用与断点续接
- Subtext Skill：潜台词拆解与角色分寸约束的 Agent 行为规范
- 拒答机制笔记含 Sandbox 默认假设、两害相权与预设前提对照实验
- 演示视频归档以 Git LFS 托管并附来源备注

## 适用场景

- 把 Inverx Skill 复用到自己的 Agent 长任务分析工作流
- 参考 Subtext 的行为规范让 Agent 少废话直接干活
- 了解针对大模型拒答机制的实测思路与对比实验

## 场景标签

`提示工程` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L1: ## 目录导航
> L26: 这套 Skill 是我在做逆向和代码分析时一点点磨出来的，主要解决用 Agent 干长任务时的几个痛点：

## 星数曲线

```mermaid
xychart-beta
    title "Inverx/Inverx-Lab 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 432 --> 443
    line [433, 434, 436, 438, 442]
```

2026-12-23 433 → 2026-12-27 442（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `e7e8de51ea73` · [字段定义](../../DATASET.md)*
