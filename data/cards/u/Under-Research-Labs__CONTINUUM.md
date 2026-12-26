# Under-Research-Labs/CONTINUUM

⭐ 34 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Under-Research-Labs/CONTINUUM) · [官网](https://continuum-nu-six.vercel.app) · 个人维护 · 中文 README

**为长时运行 AI agent 提供可验证语义检查点与崩溃恢复的库**

面向长时运行 AI agent 的状态恢复基础设施：以语义检查点（非对话转储）保存任务状态，恢复前对当前环境做逐项重校验，过期沿依赖图传播；幂等动作账本拒绝重复副作用，哈希链事件日志提供防篡改验证，并通过默认拒绝的 MCP server 暴露。提供 PyPI 包、Homebrew、Docker、CLI 与 Python 库多种使用形式，适配 Claude Code/Gemini CLI/Codex 等编码 CLI 与 LangGraph/LangChain 等框架；核心运行时仅依赖 pydantic，浏览器与 Kubernetes 适配器为可选扩展，kubectl 与集群为外部前置条件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语义检查点 + 恢复前环境独立重校验
- 幂等动作账本与强制网关，未声明的副作用在触发前被拒绝
- 哈希链防篡改事件日志（61 种事件类型）带完整性验证
- 七种恢复模式与确定性的下一步动作契约

## 适用场景

- agent 长任务中途崩溃后从检查点恢复而不重放全部工作
- 给编码 CLI 会话接入钩子，捕获文件写入作为证据并拦截未声明副作用
- 模型切换时让另一模型基于已验证状态安全续跑

## 场景标签

`Agent 框架` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  CONTINUUM: Verifiable semantic recovery for long-running AI agents.
> L134: |Harness|How does the agent call tools and make progress toward a goal?|Outside CONTINUUM. Wiring points ship in `
> L166: |Framework adapters|Generic Python, OpenAI Agents SDK, LangGraph, and LangChain integrations|

## 星数曲线

```mermaid
xychart-beta
    title "Under-Research-Labs/CONTINUUM 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 25 --> 35
    line [26, 27, 28, 31, 33, 34, 34]
```

2026-11-27 26 → 2026-12-26 34（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a4a4dcfa2b1c` · [字段定义](../../DATASET.md)*
