# rohitg00/agentmemory

⭐ 31,098 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/rohitg00/agentmemory) · [官网](https://www.agent-memory.dev) · 个人维护 · 中文 README

**为 AI 编码代理提供本地持久化记忆的存储与检索服务**

AgentMemory 将编码会话的决策与修复记录捕获为可检索记忆，通过本地服务在多个代理工具间共享。机制上提供 54 个 MCP 工具、12 个自动 hooks、REST API 与本地查看器；默认本地优先存储，无密钥模式下用 BM25 关键词检索，可选本地嵌入模型实现语义搜索，秘密清洗与离线回放内建。支持 Windows 用 WSL2 或原生方式安装，跨语言客户端经 HTTP 接入。README 中的检索基准为自报结果，仅测量检索环节。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.8 天,年发版 52,50 位贡献者
- 涨星:近 1 天 **+52**(自 20261016 起算)
- 安装:npm 包 `@agentmemory/agentmemory` 月下载 35,160
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 54 个 MCP 工具与 12 个自动 hooks 实现会话捕获与召回
- 无 API key 的 BM25 关键词检索，本地嵌入（all-MiniLM-L6-v2）实现端上语义搜索
- 支持 Python/Go/Rust 等任意 HTTP 客户端经 REST API 接入
- 30+ 个代理/客户端的接入指南与统一连接命令 agentmemory connect

## 适用场景

- 在 Claude Code 中保存决策，之后在 Codex 中召回
- 多代理工具间共享同一份项目历史记忆
- 离线环境下用本地嵌入做语义记忆检索
- 通过查看器浏览、编辑与导出已保存的记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18:  AgentMemory gives AI agents persistent, local-first memory.
> L96: AgentMemory captures coding sessions, makes decisions and fixes searchable, and lets your agents recall them later.
> L171: Browse agent and client setup guides or use the JSON catalog to find the right command and where to run it. The co

## 星数曲线

```mermaid
xychart-beta
    title "rohitg00/agentmemory 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 30537 --> 31149
    line [30588, 30610, 30635, 30652, 30672, 30700, 30732, 30753, 30763, 30774, 30794, 30812, 30851, 30871, 30886, 30901, 30911, 30933, 30952, 30974, 30992, 31008, 31027, 31040, 31059, 31067, 31098]
```

2026-11-26 30,588 → 2026-12-25 31,098（+510）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `47ca05b224b3` · [字段定义](../../DATASET.md)*
