# Jgracier/ClikCode

⭐ 10 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Jgracier/ClikCode) · [官网](https://github.com/Jgracier/ClikCode) · 个人维护

**为开发者在终端/VS Code 中统一管理多个 AI 编码工具的 harness**

ClikCode 位于多个 AI 编码工具之前，接入 29 个 provider（含 4 个实验性 ACP agent），提供统一登录、统一会话列表与统一按键操作。基于 ACP 接口驱动对话，ACP 不支持的选项回退到工具自身 CLI 路径；账号用尽时自动切换到同一工具的其他账号并迁移原会话文件续聊。支持把工具独立开始的会话收编为可跨工具续接的会话，多机同步由 ClikCode Remote 提供。要求 Node.js 22.12+，通过 npm 安装，另有 VS Code 扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 29 个编码 agent，统一登录、统一会话列表与统一按键
- 账号用量用尽时自动切换账号并携带完整会话上下文续聊
- 可收编 Claude Code/Codex 等工具独立创建的会话并在任意工具续接
- 通过 `clikcode acp add` 注册任意 ACP agent

## 适用场景

- 同时管理多个订阅账号并在用量用尽时无缝继续会话
- 在多个编码 agent 之间迁移和续接同一对话
- 在终端与 VS Code 中使用同一套会话与快捷键

## 场景标签

 · 领域:开发者工具/AI 编码工具编排

## 证据(README 行号)

> L3: **The harness that logs in all your favorite AI coding providers — in the terminal and in VS Code.** Chats you can r
> L11: ClikCode sits in front of 29 of them, including four newer ACP agents under
> L67: Requires **Node.js 22.12 or newer**. Nothing to configure. You do not need any

## 星数曲线

```mermaid
xychart-beta
    title "Jgracier/ClikCode 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-26", "2027-01-02"]
    y-axis "stars" 7 --> 11
    line [8, 10, 10]
```

2026-10-18 8 → 2027-01-02 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c8705bb919a7` · [字段定义](../../DATASET.md)*
