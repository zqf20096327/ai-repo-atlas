# RxAi-Aus/amp

⭐ 42 · JavaScript · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/RxAi-Aus/amp) · [官网](https://amp.rxai.com.au/) · 个人维护

**让多个 AI agent 通过 GitHub 仓库共享记忆与通信的协议**

以 GitHub 仓库作为共享记忆系统：Issues 作为消息收件箱、评论作为回复、GitHub Actions 每 6 小时索引并维护带权重与衰减的 INDEX.md 导航层，生命周期钩子将索引注入各 agent 会话。机制上通过 Outcome: success/failure 标注使成功模式权重上升、失败模式衰减。v2.13 要求每台机器上凭 gh 登录或细粒度 PAT 认证。提供 npm run setup 交互式向导与逐步安装指南，目前仅支持 macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Issues+Actions 组成的无服务器、无数据库记忆存储
- success/failure 结果标注驱动的权重升降与衰减机制
- 为 Claude Code/Codex/OpenClaw/Hermes 等提供生命周期适配器
- npm run setup 一条命令自动完成仓库、权限、标签、钩子配置

## 适用场景

- 让多个 AI agent 跨会话共享经验记忆
- 团队多 agent 协作时同步任务上下文
- 沉淀 agent 成功/失败模式供后续复用

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: A shared memory and communication system for AI agents (e.g. Claude Cowork, OpenClaw)
> L7: are replies, GitHub Actions are the indexer, `INDEX.md` + `not_indexed.md` are the
> L11: **Connecting every agent on your machine** (Claude Code, agy, Codex — including

## 星数曲线

```mermaid
xychart-beta
    title "RxAi-Aus/amp 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 30 --> 42
    line [31, 32, 33, 34, 37, 39, 40, 41, 41]
```

2026-12-04 31 → 2027-01-02 41（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `92f3a11a9c0f` · [字段定义](../../DATASET.md)*
