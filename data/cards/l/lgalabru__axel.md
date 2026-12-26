# lgalabru/axel

⭐ 379 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/lgalabru/axel) · [官网](https://axel.md) · 组织维护

**为 Rex 终端编排多个编码 agent 的线程与命名代理管理器**

运行于 Rex 终端的 agent 编排程序：以线程组织任务，线程以签名事件记录，可在多台机器间合并续接；支持创建多个命名 agent，各自拥有 Ed25519 密钥、权限、预算与技能集。通过 Agent Client Protocol 内置适配器驱动 Claude Code 与 Codex，并经 ACP 模式接入 Antigravity、Hermes、OpenCode、Goose 等多个 harness；提供 Nous Portal 代理密钥转发、token 用量仪表盘、远程主机托管与 AXEL.md 统一技能配置。需安装 Rex 且依赖一个编码 agent harness。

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

- 线程以签名事件持久化，跨机器合并并可远程续接
- 经 ACP 内置适配器（无 Node）驱动 Claude Code 与 Codex
- 每 agent 独立 Ed25519 密钥、权限、预算与技能集
- axel usage 用量仪表盘按 agent/模型/线程统计 token 与成本

## 适用场景

- 在终端里用多个 agent 分工完成构建与代码评审
- 合上笔记本后继续运行并从其他机器接续任务
- 用统一密钥代理管理 Claude Code/Codex/Antigravity 的登录
- 统计与解读多 agent 的 token 消耗与费用去向

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L8:  Agent orchestration, designed for Rex.
> L57: `codex`, `antigravity`, `cursor/sonnet`. Axel drives Claude Code and Codex over the Agent
> L194: An agent runs on a harness: a coding agent's own CLI, which Axel drives over ACP. Install the

## 星数曲线

```mermaid
xychart-beta
    title "lgalabru/axel 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 323 --> 386
    line [328, 329, 330, 331, 334, 335, 337, 339, 352, 359, 367, 369, 370, 372, 375, 376, 377, 379, 380, 381, 378, 379]
```

2026-11-27 328 → 2026-12-26 379（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 low · 依据 README sha `b8802daf9eb9` · [字段定义](../../DATASET.md)*
