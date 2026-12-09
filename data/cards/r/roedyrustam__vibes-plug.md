# roedyrustam/vibes-plug

⭐ 132 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/roedyrustam/vibes-plug) · [官网](https://roedyrustam.github.io/vibes-plug/) · 个人维护 · 中文 README

**给 6 款 AI 编程 IDE 提供技能与多智能体编排的插件**

以 CLI/插件形式发布的 AI Agent Swarm 工具：包含 179 个领域技能与 9 个专职子代理，安装到 Antigravity、Cursor、Claude Code、Windsurf、Codex、Trae 等编程环境中使用。核心机制包括 Swarm Director 编排、P1–P7 工程引擎（提示缓存编译、AST 检查、WASM 沙箱执行、SMT 不变量验证等）、原生 MCP 服务器（51 个工具）、`vibes create-agent` 自定义子代理生成。提供一行 shell 安装器与单二进制打包；技能覆盖前端、后端、支付、安全、DevOps 等类别。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 179 个领域技能 + 9 个子代理，通过 Fan-Out/Fan-In 与 Critic-Validator 循环编排
- 原生 Stdio & SSE MCP 服务器，含 51 个工具
- P1–P7 引擎：提示缓存编译、AST 子图检查、PRM 仲裁、WASM 沙箱、SMT 验证
- `vibes create-agent` 可跨 Antigravity/Cursor/Claude Code 生成自定义子代理

## 适用场景

- 在 Cursor 或 Claude Code 中一键安装多智能体开发工作流
- 用零到生产编排器驱动全栈项目从设计到部署
- 通过 MCP 服务器为自有 agent 提供工具能力

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Turn any IDE into an autonomous 179-agent software development studio.**
> L50: |**Native MCP Server**|❌ None|❌ None|🔌 **Stdio & SSE MCP v1.x Server with 51 Frontier Tools & Profile Masking**|
> L52: |**IDE Portability**|❌ Locked to one interface|⚠️ Cursor only|🌐 **Antigravity, Cursor, Claude Code, Codex, Windsurf

## 星数曲线

```mermaid
xychart-beta
    title "roedyrustam/vibes-plug 星数(近 10 点)"
    x-axis ["2026-11-10", "2026-11-13", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-09"]
    y-axis "stars" 124 --> 133
    line [125, 126, 127, 128, 129, 130, 129, 131, 132, 132]
```

2026-11-10 125 → 2026-12-09 132（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `cbb5405f4d87` · [字段定义](../../DATASET.md)*
