# Inverx/Inverx-Lab

⭐ 436 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Inverx/Inverx-Lab) · 个人维护 · 中文 README

**AI 安全研究与自研 Agent Skill 的个人整理仓库**

个人维护的研究型仓库，收录三部分内容：Inverx 分析工作区 Skill（用 init_workspace.py 限定写入目录、按 tool.md 清单调用工具与统一 MCP 入口、通过 workspace-config.json 支持断点续接）、Subtext Skill（约束 Agent 的行为规矩与人设分寸）、以及 Let-Model-Do 笔记记录大模型拒答机制的实测想法与对比实验。另含实验演示视频归档（Git LFS 托管）。面向对 AI 安全、Agent Skill 编写与逆向分析感兴趣的读者，无安装运行流程，按 MIT 开源。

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

- Inverx Skill：目录写入边界锁定、工具清单化调用、断点续接与学习卡输出
- Subtext Skill：五条行为规矩、潜台词拆解剧本与人设分寸约束
- 拒答机制笔记含 Sandbox 默认假设与二选一差分对比实验
- 演示视频归档并逐条备注来源与状态

## 适用场景

- 参考他人如何为 Agent 编写带约束的工作区 Skill
- 了解针对模型拒答边界的实测思路与实验记录
- 搭建逆向/代码分析的 Agent 工作流时借鉴工具清单组织方式

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: |**Inverx Skill**|`inverx/SKILL.md`|我自己写的分析工作区 Skill：限制目录写入边界、按清单调工具、支持断点续接，并带分步汇报和「学习卡」|
> L7: |**Let Model Do 笔记**|`Let-Model-Do.md`|我在研究大模型拒答机制过程中的思路整理（Sandbox 默认假设、Skill 续接、上下文语境、产物飞轮、两害相权对比实验等）|
> L26: 这套 Skill 是我在做逆向和代码分析时一点点磨出来的，主要解决用 Agent 干长任务时的几个痛点：

## 星数曲线

```mermaid
xychart-beta
    title "Inverx/Inverx-Lab 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 432 --> 435
    line [433, 434]
```

2026-12-23 433 → 2026-12-24 434（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `03aefeb485d5` · [字段定义](../../DATASET.md)*
