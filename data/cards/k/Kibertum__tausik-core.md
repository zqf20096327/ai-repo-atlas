# Kibertum/tausik-core

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Kibertum/tausik-core) · [官网](https://tausik.tech) · 个人维护

**为 AI 编码 agent 提供任务门禁与完成证据校验的控制层**

TAUSIK 叠加在既有 AI 编码 agent（Claude Code、Cursor、Codex 等）之上的校验与控制层：任务开始前须有验收标准，任务关闭前须有针对当前 commit 的通过检查，否则 fail-closed 阻断；可选 ed25519 签名回执支持离线验证。以 MCP（152 个工具）与 hooks（25 个）接入宿主 IDE，项目记忆存于本地 SQLite，含 25 个栈感知验证套件与度量/模型路由。Python 3.11+ 与 git 必需，0 核心依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 152 个 MCP 工具与 25 个实时 hooks（任务门禁、bash 防火墙、push 门禁等）
- ed25519 签名回执可离线验证，绑定当前 commit
- 项目记忆与共享知识库存储于本地 SQLite
- 15249 测试、76% 记录覆盖率、0 核心依赖（Python 标准库）

## 适用场景

- 要求 AI 编码 agent 先写验收标准再改代码
- 防止 agent 在无证据情况下宣告任务完成
- 记录失败尝试供后续会话复用
- 为已完成的 AI 任务生成可离线核验的审计回执

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: TAUSIK sits on top of the AI coding agent you already use — Claude Code, Cursor, Codex and others — and checks its w
> L11: **Where it sits.** The field calls this discipline *harness engineering*: a harness is the agent loop, the tool int
> L46: Then **restart your IDE**. The IDE talks to TAUSIK through MCP (Model Context Protocol, the standard way an AI agen

## 星数曲线

```mermaid
xychart-beta
    title "Kibertum/tausik-core 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-27 19 → 2026-12-26 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ede051ed7e1b` · [字段定义](../../DATASET.md)*
