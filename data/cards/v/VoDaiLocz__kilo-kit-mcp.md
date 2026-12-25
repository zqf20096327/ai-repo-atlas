# VoDaiLocz/kilo-kit-mcp

⭐ 29 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/VoDaiLocz/kilo-kit-mcp) · [官网](https://glama.ai/mcp/servers/VoDaiLocz/kilo-kit-mcp/) · 个人维护

**给 AI 编码代理加治理护栏的 MCP 服务器：规划、记忆与完成前校验**

一个以 Node.js 运行的 MCP 服务器，作为宿主编码代理（Cursor、GitHub Copilot、Claude Code、Gemini CLI、Windsurf 等）与代码库之间的监督层：提供 26 个 MCP 工具与 182 个内置技能，实施 C4 五门生命周期（探查→推理→审批→受控执行→验证反思）、未读文件禁止写入、3 次重复动作后熔断、SQLite FTS5 BM25 跨会话记忆，以及自动将解决经验合成为 SKILL.md。支持 4 级任务分级，Tier 3 强制人工检查点。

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

- 26 个 MCP 工具与 182 个内置技能，经 kilo_get_skill 模糊别名加载
- Pre-Flight Grounding Lock：未读文件在协议层拒绝修改
- 熔断器在 3 次连续相同动作后停止执行并要求根因分析
- SQLite FTS5 BM25 跨会话持久记忆，Gate 5 反思自动合成新技能

## 适用场景

- 给 Claude Code / Cursor 等 MCP 客户端加护栏，阻止盲改与循环重试
- 让代理跨会话记住架构决策与已验证的修复方案
- 对数据库迁移、鉴权等高风险变更强制人工检查点

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: Kilo-Kit is an enterprise-grade Model Context Protocol (MCP) server and supervisor engine that transforms raw LLM c
> L99: Kilo-Kit integrates natively into any MCP-compliant editor or CLI agent.
> L136: ## 🧰 MCP Tools Suite (26 Tools)

## 星数曲线

```mermaid
xychart-beta
    title "VoDaiLocz/kilo-kit-mcp 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-12", "2026-12-25"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-26 28 → 2026-12-25 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fd7e7bd8a7fa` · [字段定义](../../DATASET.md)*
