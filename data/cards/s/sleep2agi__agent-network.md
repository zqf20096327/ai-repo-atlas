# sleep2agi/agent-network

⭐ 137 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/sleep2agi/agent-network) · [官网](https://anet.sh) · 组织维护 · 中文 README

**自托管的多 agent 编排网络：跨机器调度编码 agent 协作**

ANet 将团队人员与 Claude Code、Codex、OpenCode、AGY、Grok 等编码 agent 连入同一私有网络：Hub 路由任务到运行对应工具的机器并把结果返回同一聊天。核心机制包括任务看板与交接状态、Hub secrets 密钥管理与权限审计、组织架构注入团队目标与 OKR、桌面/移动端语音通话与发送前确认。可桌面应用本地运行、ANet Cloud 托管或 CLI 自托管（需 Node.js ≥ 22.13 与 Bun ≥ 1.2），组件分别以 Apache-2.0/MIT 许可发布。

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

- Hub 将任务路由到运行对应编码工具的机器并回传结果
- 桌面、移动、Web 与 CLI 多端客户端，支持语音通话与共现 TUI
- 任务看板、组织架构与 OKR 上下文注入、密钥轮换与权限审计
- Skills Hub 支持共享可复用的技能与团队规则

## 适用场景

- 让分布在多台机器上的编码 agent 分工处理同一任务
- 通过手机给团队 agent 派活并跟踪进度
- 企业自托管私有网络统一管理 agent 访问权限

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Agent Network (ANet)** connects your team with Codex, Claude Code, AGY and OpenCode in one private network across 
> L116: Your phone and computers connect to the same Hub. It routes each task to the machine running the coding tool and r
> L130: - **Claude Code** · `claude-code-cli` uses `claude auth login`. Choose `claude-agent-sdk` to connect a compatible 

## 星数曲线

```mermaid
xychart-beta
    title "sleep2agi/agent-network 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 125 --> 138
    line [127, 126, 127, 128, 129, 130, 131, 133, 134, 136, 137, 137]
```

2026-12-02 127 → 2026-12-31 137（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `00561e778121` · [字段定义](../../DATASET.md)*
