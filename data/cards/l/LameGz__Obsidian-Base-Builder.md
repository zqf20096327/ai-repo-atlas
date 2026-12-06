# LameGz/Obsidian-Base-Builder

⭐ 13 · Python · 推送 2026-12-04 · [GitHub](https://github.com/LameGz/Obsidian-Base-Builder) · [官网](https://github.com/LameGz/Obsidian-Base-Builder/releases/latest) · 个人维护 · 中文 README

**一条命令把 Obsidian 变成中文 PARA 知识库与 AI 智能体会话记忆库**

一个 Python CLI 工具（obb），用一条命令生成中文 PARA 目录结构、原生 Bases 看板、模板与分类字典的 Obsidian Vault，零第三方依赖、不装社区插件即可使用。核心机制是把 Claude Code/Codex/Cursor 等智能体会话脱敏归档，经蒸馏与人工复核后晋升为正式知识，通过内置中英混合 BM25 检索召回；自动写入限定在标记区内，人工修改在重跑同步后保留。需要 Python 3.10+ 与支持原生 Bases 的 Obsidian 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捕获→蒸馏→复核晋升→BM25 召回的四步会话记忆闭环
- 落盘前自动脱敏 PEM 私钥、sk-*/ghp_* 等常见凭据模式
- 以稳定 uid 幂等合并会话，标记区内自动写入不覆盖人工笔记
- 一键导出 Claude/Codex/Cursor/OpenCode 的 Hook、Skill 与 MCP 集成配置

## 适用场景

- 把每天与 Claude Code/Cursor 的架构讨论沉淀为可检索的知识库
- 为个人 AI 智能体提供本地记忆召回与经验溯源
- 快速搭建带看板与日志体系的中文 PARA 知识管理 Vault

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **把 Obsidian 打造成开箱即用的个人知识库 + AI 智能体记忆中枢。**
> L13: 很多人搭完 Obsidian 知识库两周就吃灰，同时每天和 Claude Code / Codex / Cursor 聊出大量有价值的架构决策和踩坑经验，却全沉在了终端历史里。`Obsidian Base Builder v2.0
> L53: `obb` 把「原始对话」和「正式知识」严格解耦，通过 **捕获 → 蒸馏 → 复核晋升 → 召回** 让 AI 真正记住你的经验，而不是把 Vault 变成聊天垃圾场：

## 星数曲线

```mermaid
xychart-beta
    title "LameGz/Obsidian-Base-Builder 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-05 13 → 2026-12-06 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a92beaff09f5` · [字段定义](../../DATASET.md)*
