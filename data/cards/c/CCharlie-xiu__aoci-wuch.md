# CCharlie-xiu/aoci-wuch

⭐ 112 · JavaScript · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/CCharlie-xiu/aoci-wuch) · [官网](https://skill.wuch-ai.net/) · 个人维护 · 中文 README

**面向 AI 编码 agent 的任务优先技能库**

以 Agent Skill 形式安装到 AI 编码助手中的可复用技能库：按「任务→目录→单个技能」的检索路径组织，agent 先读 capabilities/index.md 目录再按命中加载对应 SKILL.md，避免启动时载入全部指南。内容覆盖工作流、推理方法、MCP 配置、UI 设计、移动端、Excel、视频处理等约 20 个能力条目，分为 Stable 与 Experimental 两级成熟度。提供 Python 脚本做本地校验与源码检出更新；部分技能标注 PRO，需通过站点订阅认证获取。许可为保留所有权利，仅限个人使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务→目录→命中单个技能的按需加载机制
- Stable/Experimental 两级成熟度索引
- git clone 作为 Agent Skill 安装，含本地校验与更新脚本
- 部分技能为 PRO 订阅制，经站点认证使用

## 适用场景

- 给 Cursor 等编码助手安装可复用工作流技能
- 让 agent 按需检索 UI 设计、Excel、移动端等任务指南
- 为团队沉淀可复用的 agent 技能条目

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **A task-first skill library for AI coding agents.**
> L11: Reusable workflows, reasoning methods, MCP setup, UI design, mobile, Excel, and video—indexed so the assistant find
> L41: User task → Read catalog → Select a match → Load its guide → Do the work

## 星数曲线

```mermaid
xychart-beta
    title "CCharlie-xiu/aoci-wuch 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-23", "2026-12-05", "2026-12-07"]
    y-axis "stars" 0 --> 124
    line [10, 107, 112, 113, 114, 113, 112, 112]
```

2026-11-07 10 → 2026-12-07 112（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `be2e46a3d1b4` · [字段定义](../../DATASET.md)*
