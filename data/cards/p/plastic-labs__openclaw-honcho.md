# plastic-labs/openclaw-honcho

⭐ 95 · TypeScript · MIT · 推送 2026-11-02 · [GitHub](https://github.com/plastic-labs/openclaw-honcho) · [官网](https://honcho.dev) · 组织维护

**为 OpenClaw 代理提供用户/代理双模型记忆的插件**

OpenClaw 的记忆插件，接入 Honcho 的 peer 范式：分别为用户与代理维护独立表征，实现随对话积累的上下文感知记忆。与内置 memory-core 并行运行而非替换，提供 honcho_context 等查询工具、消息捕获与上下文注入，支持遗留记忆文件的非破坏性迁移、噪声消息过滤、群聊中按发送者拆分 peer，可配置托管 API 或自托管端点。通过 openclaw 插件命令安装。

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

- 基于 Honcho peer 范式分别建模用户与代理的记忆
- 与 memory-core 并行运行，不占用 memory 插槽
- 遗留记忆文件（USER.md/MEMORY.md 等）非破坏性上传迁移
- 群聊中按 sender_id 为每位参与者建立独立 peer 记忆

## 适用场景

- 让 OpenClaw 代理长期记住用户偏好并随时间改进对话
- 在 Discord/Slack 群聊中为每个参与者维护独立记忆
- 将既有文件式记忆迁移到 Honcho 托管存储

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: AI-native memory with dialectic reasoning for OpenClaw. Uses Honcho's peer paradigm to build and maintain separate m
> L12: openclaw plugins install @honcho-ai/openclaw-honcho
> L36: Honcho does not take `plugins.slots.memory`. `memory-core` (or whichever memory plugin you select) keeps the slot, 

## 星数曲线

```mermaid
xychart-beta
    title "plastic-labs/openclaw-honcho 星数(近 7 点)"
    x-axis ["2026-10-26", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-28"]
    y-axis "stars" 86 --> 96
    line [87, 90, 94, 95, 87, 95, 95]
```

2026-10-26 87 → 2026-11-28 95（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `67bda6836b29` · [字段定义](../../DATASET.md)*
