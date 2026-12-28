# plastic-labs/openclaw-honcho

⭐ 98 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/plastic-labs/openclaw-honcho) · [官网](https://honcho.dev) · 组织维护

**OpenClaw 的记忆插件：为用户与 agent 各建独立记忆模型**

面向 OpenClaw agent 的记忆插件，基于 Honcho 的 peer 范式分别为用户和 agent 建立并维护表征，提供 honcho_* 工具、prompt 指引与消息捕获。与内置 memory-core 并行运行而非替换，可将 USER.md/MEMORY.md 等既有记忆文件非破坏性迁移上传。支持 Honcho 云或自托管部署，配置可经 SecretRef 避免密钥入文件；群聊中按发送者 ID 为每个参与者分配独立 peer。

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

- 为用户与 agent 分别维护独立记忆表征的 peer 范式
- 旧记忆文件非破坏性迁移上传（原文件不删除不移动）
- 内置噪音模式过滤心跳/提醒等样板消息，支持自定义正则
- 多参与者场景按平台 sender ID 自动分配独立 peer

## 适用场景

- 让 OpenClaw agent 跨会话记住用户偏好与上下文
- 把既有文件式记忆迁移到 Honcho 云端
- Discord/Slack 群聊中为每位参与者保留独立记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Honcho Memory Plugin for OpenClaw
> L5: AI-native memory with dialectic reasoning for OpenClaw. Uses Honcho's peer paradigm to build and maintain separate m
> L38: Honcho does not take `plugins.slots.memory`. `memory-core` (or whichever memory plugin you select) keeps the slot, 

## 星数曲线

```mermaid
xychart-beta
    title "plastic-labs/openclaw-honcho 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-16", "2026-12-26", "2026-12-28"]
    y-axis "stars" 94 --> 99
    line [95, 96, 97, 98, 98]
```

2026-11-29 95 → 2026-12-28 98（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `62d7e4bf4819` · [字段定义](../../DATASET.md)*
