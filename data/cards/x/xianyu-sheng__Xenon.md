# xianyu-sheng/Xenon

⭐ 56 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/xianyu-sheng/Xenon) · [官网](https://github.com/xianyu-sheng/Xenon#readme) · 个人维护 · 中文 README

**可验证交付的 AI 编码代理框架：让"完成"可核查**

Xenon 是一个 Python 编写的 AI 编码代理 harness，围绕单循环内核（LoopRuntime）与追加式账本组织执行：模型只能提出动作，确定性策略决定是否执行，只有 Finalizer 可提交交付；每个工具调用记录为带哈希链的回执，声明必须绑定事实，不可验证的要求标记为 abstain，缺口成为阻止交付的 debt。支持双向 MCP（消费其他 MCP 服务器并可被 Claude Code 调用）、TypeScript/Ink 终端 UI 与本地 dashboard。要求 Python 3.10–3.12 与 Node.js 20+，README 自称 research beta，不建议生产使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个工具调用生成 typed receipt，账本支持 /evidence 复核与字节级重放（I7）
- 单向交付边界：仅 Finalizer 提交，preflight 审计失败即回滚
- 双向 MCP：可被 Claude Code 注册调用，也可消费其他 MCP 服务器
- git push 与破坏性命令需人工批准，无审批通道时 fail-closed

## 适用场景

- 需要每步操作留痕、可审计回放的编码代理任务
- 通过 Claude Code 以 MCP 方式调用可核查的子代理
- 审计其他 agent 的 transcript，区分矛盾与不可验证声明

## 场景标签

`Agent 框架` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L30: > **The model proposes; the harness proves.** Xenon does not use an LLM judge or seven isomorphic engines. It keeps
> L42: - **Bidirectional MCP**: Xenon consumes other MCP servers and **runs as one** for Claude Code and friends.
> L150: Xenon exposes "run a task / read the evidence / audit someone else's transcript" to other agents:

## 星数曲线

```mermaid
xychart-beta
    title "xianyu-sheng/Xenon 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-19", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-06"]
    y-axis "stars" 53 --> 57
    line [54, 56, 55, 56, 55, 56, 56]
```

2026-11-06 54 → 2026-12-06 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c2f4d37f7c40` · [字段定义](../../DATASET.md)*
