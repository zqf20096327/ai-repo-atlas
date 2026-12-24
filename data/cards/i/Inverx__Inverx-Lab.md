# Inverx/Inverx-Lab

⭐ 434 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Inverx/Inverx-Lab) · 个人维护 · 中文 README

**个人整理的 Agent Skill 与 AI 安全/逆向研究笔记集**

仓库收录作者自制的两个 Agent Skill 与一篇研究笔记：Inverx Skill 为逆向与代码分析工作区，含写入边界检查脚本、工具清单复用、断点续接配置和学习卡机制；Subtext Skill 定义五条行为规矩、潜台词拆解与角色分寸配套文件；笔记整理大模型拒答机制实测观察。SKILL.md 需配到用户自己的 agent 环境使用，tool.md 需按本机环境修改路径。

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

- Inverx Skill 提供 init_workspace.py 目录写入边界检查与固定分层输出
- workspace-config.json + 完整分析报告.md 支持中断后断点续接
- Subtext Skill 含 subtext-playbook.md 与 persona-boundaries.md 配套文件
- tool.md 已脱敏，可按本机环境修改后复用

## 适用场景

- 给支持 SKILL.md 的 agent 配置逆向/代码分析工作区规范
- 希望 agent 在长任务中断后能续接进度
- 参考降低模型拒答机制的实测思路笔记

## 场景标签

`提示工程` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L5: |**Inverx Skill**|`inverx/SKILL.md`|我自己写的分析工作区 Skill：限制目录写入边界、按清单调工具、支持断点续接，并带分步汇报和「学习卡」|
> L6: |**Subtext Skill**|`Subtext/SKILL.md`|灵感来自《大明王朝 1566》的“嘉靖揣意 / 严嵩办事” Skill：揣摩潜台词直接干活、零进言零辩解、按 `tool.md` 办事|
> L7: |**Let Model Do 笔记**|`Let-Model-Do.md`|我在研究大模型拒答机制过程中的思路整理（Sandbox 默认假设、Skill 续接、上下文语境、产物飞轮和国模观察）|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `cba7041c3efc` · [字段定义](../../DATASET.md)*
