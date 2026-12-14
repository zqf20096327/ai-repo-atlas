# plur-ai/plur

⭐ 327 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/plur-ai/plur) · [官网](https://plur.ai) · 组织维护

**为 AI agent 提供本地共享记忆的 MCP 记忆层**

PLUR 是面向 MCP 工具（Claude Code、Codex、Cursor、OpenCode 等）的本地优先共享记忆层：以纯文本 YAML 'engram' 形式把 agent 的纠正、偏好与约定持久化到磁盘，跨会话、跨工具复用。检索采用 BM25 + 本地嵌入的混合方案，可选用 BGE 重排序器，无云端调用、本地免费；通过 MCP server 与 hooks 自动注入记忆，支持 domain/scope 分域与团队远程存储。安装依赖 Node.js 22.13+，通过 npm 全局安装后由 plur init/doctor 配置各编辑器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先、纯文本 YAML 存储，可读取/更正/删除，无云端与 API 调用
- 混合检索（BM25+嵌入）并可选用本地 BGE 重排序，附可复现基准 harness
- 为 Claude Code/Codex/Cursor/OpenCode 提供 init 自动配置 hooks 与 MCP 注册
- 支持 domain/scope 多项目分域与团队远程共享存储

## 适用场景

- 让多个 AI 编码工具共享同一份项目约定与纠正记忆
- 本地/离线环境下为 agent 提供零成本持久记忆
- 团队按 scope 共享知识，避免全局记忆污染各项目

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: Persistent, **open** memory for AI agents — local-first, zero-cost, shared across MCP tools (Claude Code, Codex, Cu
> L56: ## Install
> L66: Restart your editor after setup. `plur init` sets up the editors it finds and installs the embedding library into `

## 星数曲线

```mermaid
xychart-beta
    title "plur-ai/plur 星数(近 12 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 316 --> 330
    line [317, 318, 319, 320, 321, 323, 325, 326, 328, 329, 327, 327]
```

2026-11-15 317 → 2026-12-14 327（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `e368736fb70c` · [字段定义](../../DATASET.md)*
