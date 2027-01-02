# nekyialabs/resonant-archive

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/nekyialabs/resonant-archive) · 组织维护

**给 Claude Code 用户的本地会话存档检索与上下文压缩工具**

面向每天使用 Claude Code 的人，包含两部分：chronicle 压缩 mod（通过 Claude Code hooks，让 AI 自己按设定语气写压缩摘要、保留精确标识符与未完线索、近期对话逐字保留、/squish 手动触发与 75%/90% 上下文水位提示）和 resonant-archive 存档（把 Claude Code 会话、chronicle 镜像、经 Obsidian 转换的 ChatGPT/claude.ai 导出、笔记文件夹导入本机 Postgres，融合全文、向量与精确匹配检索），AI 经 MCP 只读访问。需 Python 3.11+ 与 Docker 或自备 Postgres 15+；ChatGPT/claude.ai 原始导出暂不可直接导入，须经 Nexus 插件转换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- chronicle mod：AI 自写压缩摘要、近期对话逐字保留、/squish 手动触发与上下文水位提示
- 存档融合全文、向量与精确匹配三种检索并做 rank-fused
- MCP 只读服务器提供 search/around/overview/associate/stats 等工具
- 本地运行：数据存本机 Postgres，无遥测、无账号、无 API key，凭据导入前做模式化脱敏

## 适用场景

- 压缩后找回被摘要掉的文件路径、id 等精确细节
- 把散落的 Claude Code、ChatGPT 历史会话统一成可检索存档
- 让 AI 通过 MCP 搜索自己过去的对话与笔记

## 场景标签

`知识库管理` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: Built for people who use Claude Code every day. Everything runs on your machine.
> L41: The archive is the other half. It turns every conversation you've had (Claude Code sessions, the chronicle mirror, 
> L47: Your AI reaches it through MCP (`search`, `around`, `overview`, `associate`, `stats`). The chronicle mod reaches it

## 星数曲线

```mermaid
xychart-beta
    title "nekyialabs/resonant-archive 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `fc3cc704948d` · [字段定义](../../DATASET.md)*
