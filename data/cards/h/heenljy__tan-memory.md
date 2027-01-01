# heenljy/tan-memory

⭐ 29 · JavaScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/heenljy/tan-memory) · 个人维护 · 中文 README

**AI Agent 的本地长期记忆引擎：零依赖、可审计**

本地记忆系统，跨会话保存用户偏好与项目决策，数据为明文 Markdown/JSONL 文件，可直接查看、编辑、备份。核心机制包括 L1 用户档案、事实条目、专题卡硬路由、journal 流水账与会话原文归档；检索 v2 基于中文双字切分与别名扩展的关键词匹配，不使用模型做语义理解。同一引擎以六种形态提供：DSH 插件（桌面/Android）、Claude Code 钩子、MCP stdio/HTTP、JavaScript 库、CLI。需 Node.js 20 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种接入形态共用一份引擎与本地记忆文件
- 记忆条目带出处标注：basis、confidence、canon、created_at
- 检索结果返回相关性分数、匹配词与命中片段，可全文检索归档原文
- 自动注入支持排除词、冷却轮数、Sticky 与注入预算

## 适用场景

- 长期编程 Agent 保留项目约定与技术决策
- 研究助手按主题整理阶段结论与出处
- 创作陪伴 Agent 维护用户偏好与角色设定

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: **同一份引擎，六种接入方式**：DSH 插件（桌面 / Android，原生自动注入）· Claude Code 钩子（自动注入）· MCP over stdio · MCP over Streamable HTTP（ChatG
> L48: |**在不同类型的宿主中使用同一套记忆引擎**|DSH 插件、Claude Code 钩子、MCP（stdio / HTTP）、JavaScript 库、CLI 六种形态共用一份引擎与一份记忆文件。见下方「适配不同的 Agent 
> L128: **一句话**：这套系统靠关键词匹配，不是语义理解。

## 星数曲线

```mermaid
xychart-beta
    title "heenljy/tan-memory 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1 --> 31
    line [3, 14, 17, 29]
```

2026-12-09 3 → 2027-01-01 29（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `087b3813b329` · [字段定义](../../DATASET.md)*
