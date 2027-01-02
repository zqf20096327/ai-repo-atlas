# tigu77/tiguclaw

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/tigu77/tiguclaw) · 个人维护

**自托管个人 AI 助手：你只说目标，它自动组装经理与子代理**

始终在线的自托管多 LLM 代理运行时，以一个主助手为唯一入口：用户陈述目标，助手按需组装经理与子代理的层级组织，深度限制为两层（经理不能再派生经理），核心强制经理收齐结果才算完成。支持 Telegram/CLI/HTTP/Web 面板多渠道共享同一身份与记忆，以后台服务常驻并自我更新。需 git、Node 22+ 与至少一个 LLM 提供商；数据（会话、记忆、数据库）保留在本地 ~/.tiguclaw。文档明确助手可访问 shell 与文件，破坏性操作有确认机制但非机械化沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 经理-子代理两层组织，由助手按目标自动组装，核心强制收齐结果
- Telegram/CLI/HTTP/Web 面板多渠道，同一身份共享记忆与会话
- 多 LLM 支持（Anthropic/OpenAI/Codex/Google/兼容端点/Ollama 本地），跨提供商回退
- 兼容 Claude Code 的工具、hooks 与 skill 格式

## 适用场景

- 把一个完整目标交给助手，由它组织经理与子代理完成并汇报结果
- 在 Telegram 手机端开始对话，回到桌面 Web 面板继续
- 接入本地 Ollama 或自有订阅/密钥作为自托管私人助手

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L12: tiguclaw is an always-on AI assistant built so that **you only ever talk to one of them**.
> L58: You need **git**, **one LLM provider** (below), and optionally a **Telegram bot**. Node 22+ too —
> L129: You need one LLM. **Ollama** (free, local, no key), **Anthropic / OpenAI API keys**, **Claude or

## 星数曲线

```mermaid
xychart-beta
    title "tigu77/tiguclaw 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-22", "2027-01-02"]
    y-axis "stars" 12 --> 17
    line [13, 14, 15, 16, 15, 15]
```

2026-12-04 13 → 2027-01-02 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d83eca54c9e2` · [字段定义](../../DATASET.md)*
