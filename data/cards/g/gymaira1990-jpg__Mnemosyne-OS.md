# gymaira1990-jpg/Mnemosyne-OS

⭐ 32 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/gymaira1990-jpg/Mnemosyne-OS) · [官网](https://g-cat.cn) · 个人维护 · 中文 README

**给 AI agent 提供可溯源长期记忆的自托管记忆系统**

面向长期运行的 AI agent 的自托管记忆系统：将对话轮次按规则抽取为编目卡片（档号、实体、证据、回溯指针），生成零 LLM token；检索服务端单次调用融合精确/关键词/时间/语义四通道并按权重与排名衰减打分；提供两跳溯源（档号→卡片→原始对话）、服务端管家任务（润色/去重/日记/补漏）与冷热分层保留。栈为 PostgreSQL 16 + pgvector + FastAPI，以 REST API、Python SDK、Hermes provider（11 工具）与 15 工具 MCP server 接入。日记生成作业脚本不随仓库分发；暂无鉴权与多租户层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则抽取生成编目卡片，结构化过程零 LLM token
- 四通道（E/C/T/S）检索服务端单次调用融合打分
- 档号→卡片→sid→原始转录的两跳溯源
- Hermes provider、15 工具 MCP server、REST API 与 Python SDK 多种接入方式

## 适用场景

- 为长期运行的 agent 提供可验证、可回溯的对话记忆
- 自托管部署 agent 记忆服务并定时生成每日日记
- 给 Hermes 或自有 agent 框架接入记忆工具

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L41: |**Agent**|Hermes memory provider (11 tools) + 15-tool MCP server + REST API + Python SDK|
> L118: Hermes memory provider (11 tools) + 15-tool MCP server, REST API, Python SDK.
> L183: |**A · API only**|REST API + Python SDK, bound to localhost|INSTALL.md|

## 星数曲线

```mermaid
xychart-beta
    title "gymaira1990-jpg/Mnemosyne-OS 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-20", "2026-12-31", "2027-01-02"]
    y-axis "stars" 30 --> 33
    line [31, 32, 31, 32, 32]
```

2026-12-03 31 → 2027-01-02 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6ef8205eea15` · [字段定义](../../DATASET.md)*
