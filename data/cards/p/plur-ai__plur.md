# plur-ai/plur

⭐ 329 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/plur-ai/plur) · [官网](https://plur.ai) · 组织维护

**给 AI 编码 agent 提供本地共享持久记忆的 MCP 工具**

以 MCP 服务器形式为 Claude Code、Codex、Cursor、OpenCode 等编码 agent 提供跨工具、跨会话的共享记忆：记忆以明文 YAML engram 存于本地磁盘，可读取、修正、删除。检索采用 BM25 + 本地嵌入混合搜索，嵌入模型缺失时回退关键词搜索；支持按 domain/scope 分域隔离项目与个人知识，并提供团队远程存储。需 Node.js 22.13+，npm 全局安装后 plur init/doctor 完成各编辑器注册。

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

- 记忆以明文 YAML 存储，本地优先，无云依赖
- BM25 + 本地嵌入混合检索，模型缺失时自动回退关键词搜索
- 通过 MCP 客户端与 hooks 适配器接入 Claude Code、Codex、Cursor、OpenCode 等
- 按 domain/scope 分域存储，支持团队远程共享范围

## 适用场景

- 让多个编码 agent 工具共享对代码风格的纠正与偏好
- 跨项目用 scope 隔离项目知识与全局个人偏好
- 团队通过远程 scope 共享 agent 学到的知识

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: Persistent, **open** memory for AI agents — local-first, zero-cost, shared across MCP tools (Claude Code, Codex, Cu
> L61: npm install -g @plur-ai/plur
> L181: Every MCP client can call PLUR's tools. Only some have an *adapter* — the hooks

## 星数曲线

```mermaid
xychart-beta
    title "plur-ai/plur 星数(近 13 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 317 --> 330
    line [318, 319, 320, 321, 323, 325, 326, 328, 329, 327, 328, 329, 329]
```

2026-11-23 318 → 2026-12-22 329（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `6d77e25f7954` · [字段定义](../../DATASET.md)*
