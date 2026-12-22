# volcengine/OpenViking

⭐ 43,936 · Python · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/volcengine/OpenViking) · [官网](https://openviking.ai) · 组织维护 · 中文 README

**给 AI Agent 统一管理记忆、知识与技能的上下文数据库**

OpenViking 以虚拟文件系统（viking:// URI）的形式组织 Agent 的知识、记忆与技能，支持 ls/read/write/grep 式浏览与目录级语义检索，目录带 L0/L1 摘要供 Agent 先判断相关性再读取全文；会话提交后抽取为可编辑的 Markdown 记忆。以 uv 安装的服务器形式提供，附 ov CLI、Python/Go/TypeScript SDK、HTTP API、桌面应用及面向 Claude Code、Cursor 等编码 Agent 的插件安装器。开源版采用 AGPLv3，另有火山引擎/BytePlus 托管版与 BYOC 商业版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.9 天,年发版 95,297 位贡献者
- 涨星:近 1 天 **+99**(自 20261016 起算)
- 平台:— · 协议:MCP / OLLAMA

## 能力要点

- 以 viking:// 虚拟文件系统统一知识、记忆与技能
- L0/L1/L2 三层上下文加载，先读摘要再读全文
- 提供 ov CLI、Python/Go/TS SDK、HTTP API 与桌面应用
- 插件安装器覆盖 Claude Code、Cursor 等多款编码 Agent

## 适用场景

- 给编码 Agent 增加跨会话的长期记忆
- 把项目文档、代码库导入为可语义检索的知识库
- 自托管部署为团队共享的 Agent 上下文服务

## 场景标签

`Agent 记忆` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L31: OpenViking is an open-source context database for AI agents — one filesystem for everything an agent knows: knowled
> L91: Set up an OpenViking server first; if you already have one, skip to Use it with your agent. Deploying your own need
> L139: Connect your coding agent to OpenViking for cross-session context. The OpenViking plugin installer covers Claude C

## 星数曲线

```mermaid
xychart-beta
    title "volcengine/OpenViking 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 42477 --> 44068
    line [42609, 42663, 42772, 42873, 42940, 42974, 43013, 43078, 43137, 43179, 43217, 43237, 43270, 43338, 43449, 43524, 43568, 43594, 43630, 43679, 43723, 43800, 43839, 43859, 43888, 43936]
```

2026-11-23 42,609 → 2026-12-22 43,936（+1,327）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `60425a68e374` · [字段定义](../../DATASET.md)*
