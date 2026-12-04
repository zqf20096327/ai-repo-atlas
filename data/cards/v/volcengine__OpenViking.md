# volcengine/OpenViking

⭐ 43,179 · Python · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/volcengine/OpenViking) · [官网](https://openviking.ai) · 组织维护 · 中文 README

**AI Agent 的上下文数据库：统一记忆、知识 RAG 与技能**

以虚拟文件系统（viking:// URI）组织 agent 的知识、记忆与技能，支持 ls/tree/read/write/grep 式浏览与目录级语义检索；目录带 L0 摘要/L1 概览/L2 详情三层加载结构。会话可提交归档并抽取为可编辑的 Markdown 记忆，VikingBot 可将素材编译为 wiki/知识图谱/报告。以开源服务端（AGPLv3）+ CLI（ov）+ Python/Go/TypeScript SDK 形式提供，另有 Volcengine/BytePlus 托管服务、桌面端（Beta）与商业自托管版。基准报告基于 LoCoMo 与 tau2-bench，评测使用 Doubao 模型。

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

- viking:// 虚拟文件系统统一知识、记忆与技能，可浏览可编辑
- 目录级作用域语义检索（find/search）与 L0/L1/L2 三层加载
- 会话提交将对话抽取为 Markdown 记忆，支持查看、编辑与合并
- 插件安装器覆盖 Claude Code、Codex、Cursor、TRAE、OpenCode 等

## 适用场景

- 给编码 agent 提供跨会话的记忆与项目上下文
- 搭建自托管的 agent 知识库 RAG 服务
- 管理并审计 agent 存储的用户偏好与经验记忆
- 为 LangChain/LangGraph 应用接入上下文存储

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L31: OpenViking is an open-source context database for AI agents — one filesystem for everything an agent knows: knowled
> L89: Set up an OpenViking server first; if you already have one, skip to Use it with your agent. Deploying your own need

## 星数曲线

```mermaid
xychart-beta
    title "volcengine/OpenViking 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 40501 --> 43422
    line [41246, 41300, 40744, 41795, 41957, 42022, 42107, 42200, 42232, 42266, 42313, 42376, 42424, 42482, 42536, 42566, 42609, 42663, 42772, 42873, 42940, 42974, 43013, 43078, 43137, 43179]
```

2026-11-01 41,246 → 2026-12-04 43,179（+1,933）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0bec3ef2d779` · [字段定义](../../DATASET.md)*
