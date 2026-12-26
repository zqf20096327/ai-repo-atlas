# HWYD/ai-mind

⭐ 19 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/HWYD/ai-mind) · 个人维护 · 中文 README

**验证 AI 应用运行时分层的 Web 骨架样例**

以可运行 Web 应用形式呈现的 AI Native Runtime Skeleton，当前处于 MVP 阶段。核心机制：API Route→chat-service→Runtime→stream-core→UI 的单向分层，NDJSON 结构化流承载正文、Tool Trace、Artifact 与错误；Capability Model 统一描述 Tool/Resource/Prompt，内置 Tool、本地 stdio MCP 与 remote Streamable HTTP MCP 经受控绑定进入 Runtime；Agent 采用明确入口、白名单能力与有限预算。基于 pnpm/Turborepo monorepo，依赖 Node 22、Docker Desktop 运行本地 PostgreSQL/Redis/RustFS。明确声明不替代 LangChain/LangGraph/Dify 等生产级 Agent 平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- NDJSON 结构化流协议统一承载正文、Tool、Artifact 与错误
- Capability Model 统一描述 Tool/Resource/Prompt 与 MCP 接入
- 受控 Agent：明确入口、白名单能力、有限预算、可观察过程
- Electron Desktop Host 支持 Windows x64 与 macOS arm64

## 适用场景

- 作为 AI Runtime 分层与流式协议设计的技术探索样例
- 研究 MCP 本地 stdio 与远程 Streamable HTTP 的最小接入闭环
- 参考受控 Agent（白名单能力、有限预算）的工程实现
- 探索 AI 应用前端的可观察流式交互设计

## 场景标签

 · 领域:LLM 基础设施/应用运行时

## 证据(README 行号)

> L3: AI Mind 是一个持续演进的 **AI Native Runtime Skeleton**。它通过一个可运行的 Web 应用，验证 AI 应用从单轮聊天走向能力接入、结构化流式协议、Skill Runtime、MCP 集成与受控
> L5: 它不是普通 AI Chat Demo，也不是完整商业化 Agent 平台；当前处于 Runtime Skeleton / MVP 阶段，适合作为 AI Runtime、AI 应用前端、MCP 接入和可观察流式交互的技术探索样例。
> L22: - 不替代 LangChain、LangGraph、Dify 或完整生产级 Agent 平台。

## 星数曲线

```mermaid
xychart-beta
    title "HWYD/ai-mind 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-26"]
    y-axis "stars" 18 --> 21
    line [20, 19, 19]
```

2026-11-27 20 → 2026-12-26 19（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `a4bed46c66ff` · [字段定义](../../DATASET.md)*
