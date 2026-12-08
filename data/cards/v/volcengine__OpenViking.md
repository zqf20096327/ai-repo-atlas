# volcengine/OpenViking

⭐ 43,270 · Python · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/volcengine/OpenViking) · [官网](https://openviking.ai) · 组织维护 · 中文 README

**AI Agent 的上下文数据库：统一记忆、知识 RAG 与技能**

开源的 Agent 上下文数据库，把知识、记忆与技能组织为 viking:// 虚拟文件系统，Agent 通过 ls/read/grep 等文件操作浏览上下文；目录带 L0 摘要与 L1 概览，支持目录范围的语义检索与会话记忆抽取。提供 ov CLI、Python/Go/TypeScript SDK、HTTP API，插件安装器覆盖 Claude Code、Cursor 等多个编码 Agent。自托管需 uv、Python 3.10+ 及含嵌入模型与 VLM 的模型提供方；开源版 AGPLv3，另有托管 SaaS 与 BYOC 商业版。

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
- L0/L1/L2 三层加载，Agent 先读摘要再决定读全文
- 支持目录范围的语义检索（find/search）而非扫描全量向量池
- 插件安装器覆盖 Claude Code、Codex、Cursor 等多个编码 Agent

## 适用场景

- 为编码 Agent 提供跨会话记忆与上下文召回
- 将项目文档/仓库导入后做目录范围的知识检索
- 把会话归档为可检查、可编辑的 Markdown 记忆

## 场景标签

`Agent 记忆` `RAG` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L7: ### The Context Database for AI Agents
> L31: OpenViking is an open-source context database for AI agents — one filesystem for everything an agent knows: knowled
> L107: uv tool install openviking --upgrade && openviking-server init

## 星数曲线

```mermaid
xychart-beta
    title "volcengine/OpenViking 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 41648 --> 43417
    line [41795, 41957, 42022, 42107, 42200, 42232, 42266, 42313, 42376, 42424, 42482, 42536, 42566, 42609, 42663, 42772, 42873, 42940, 42974, 43013, 43078, 43137, 43179, 43217, 43237, 43270, 43270]
```

2026-11-08 41,795 → 2026-12-08 43,270（+1,475）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9e20d43ba726` · [字段定义](../../DATASET.md)*
