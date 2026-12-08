# awrshift/agent-memory-kit

⭐ 33 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/awrshift/agent-memory-kit) · 个人维护

**给 Claude Code 加可读记忆的插件：纯文本文件+用户审批**

一个 Claude Code 插件，为单人跨多个客户/项目使用 agent 的场景提供持久记忆：记忆以带日期的纯文本行存放在用户自己的目录（热缓存 MEMORY.md、会话交接笔记、知识库与规则），由 hooks 在每次会话开始时加载。任何内容升格为规则或知识文章都需用户明确同意（模式需在 3+ 天出现）。四个 hooks 负责会话加载、压缩前检查、密钥文件拦截与会话计数；另含 close-session、memory-audit、setup、tour 四个 skills。无数据库、无服务、无 API key，MIT 许可，独立项目、非 Anthropic 官方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记忆为仓库内的纯文本带日期行，可读、可 diff、可提交共享
- hooks 在会话开始注入记忆，pre-compact 防未保存即压缩
- guard-secrets 阻止私钥/证书文件进入 transcript（崩溃即阻断）
- 按客户一目录隔离工作产物，记忆与规则跨项目共享

## 适用场景

- 一名自由职业者用 Claude Code 同时服务多个客户，切换上下文不重复解释
- 希望 agent 记住偏好但每条规则都经自己审批
- 多台机器或多人协作时通过 git 共享项目记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: A Claude Code plugin for one person running several clients and projects: it gives the agent a memory made of plain
> L15: Claude Code plugin
> L24: How it works: you talk, Claude Code writes plain files in your folder, hooks load them at the next start

## 星数曲线

```mermaid
xychart-beta
    title "awrshift/agent-memory-kit 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-16", "2026-12-08"]
    y-axis "stars" 32 --> 35
    line [34, 33, 33]
```

2026-11-08 34 → 2026-12-08 33（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `00b241afa645` · [字段定义](../../DATASET.md)*
