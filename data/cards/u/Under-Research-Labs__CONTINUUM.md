# Under-Research-Labs/CONTINUUM

⭐ 34 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Under-Research-Labs/CONTINUUM) · [官网](https://continuum-nu-six.vercel.app) · 组织维护 · 中文 README

**长时运行 AI Agent 的可验证崩溃恢复与状态持久化库**

面向长时间运行的 AI Agent（数百次 LLM 调用、工具调用、文件与数据库写入）提供崩溃后的恢复能力：不保存对话记录，而是构建版本化语义检查点，恢复前逐项对当前环境做再验证，陈旧性沿依赖图传播。配套幂等动作账本（拒绝重复副作用）、哈希链防篡改事件日志与默认拒绝的 MCP 服务器， agent 报告的进展标记为需复核而非自证。核心库运行时依赖仅 pydantic，其余为可选扩展；以 Python 库+CLI+MCP 服务器形态发布。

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

- 语义检查点 + 恢复前独立环境再验证，陈旧性沿依赖图传播
- 幂等动作账本与强制门：未声明的副作用在触发前被拒绝
- 哈希链防篡改事件日志（61 种事件类型）带完整性校验
- 默认拒绝 MCP 服务器（14 个工具，只读/写入分离 + 调用方白名单）

## 适用场景

- 长任务 Agent 崩溃后从语义检查点恢复且不重复副作用
- 为 Claude Code / Gemini CLI / Codex 等编码 Agent 接入证据捕获与恢复钩子
- 对 Agent 状态做溯源审计，要求进展可独立验证

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  CONTINUUM: Verifiable semantic recovery for long-running AI agents.
> L30: Modern AI agents run long tasks (hundreds of LLM calls, tool invocations, file and database writes). When they cras
> L134: |Harness|How does the agent call tools and make progress toward a goal?|Outside CONTINUUM. Wiring points ship in `

## 星数曲线

```mermaid
xychart-beta
    title "Under-Research-Labs/CONTINUUM 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2027-01-02"]
    y-axis "stars" 25 --> 35
    line [26, 27, 28, 31, 33, 34, 34]
```

2026-12-04 26 → 2027-01-02 34（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `44a558d28c86` · [字段定义](../../DATASET.md)*
