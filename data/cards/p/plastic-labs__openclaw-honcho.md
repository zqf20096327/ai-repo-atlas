# plastic-labs/openclaw-honcho

⭐ 97 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/plastic-labs/openclaw-honcho) · [官网](https://honcho.dev) · 组织维护

**为 OpenClaw 代理接入 Honcho 记忆服务的插件**

OpenClaw 的记忆插件，通过 Honcho 的 peer 范式分别为用户和代理建立并维护独立表示，使对话具备跨会话的上下文记忆。与内置 memory-core 并行运行而非替换，提供 honcho_* 工具集、消息捕获与提示注入；支持浏览器 OAuth 登录 Honcho 云、API key 或自托管实例，可将旧有记忆文件非破坏性迁移上传，并提供噪声消息过滤与多参与者身份映射。通过 openclaw 插件命令安装，无本地基础设施要求。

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

- peer 范式分别建模用户与代理，支持上下文注入与记忆检索工具（honcho_context/honcho_ask 等）
- 旧记忆文件（USER.md/MEMORY.md 等）非破坏性迁移上传
- 浏览器 OAuth/API key/自托管三种接入方式，无需本地基础设施
- 群聊中按发送者平台 ID 为每个参与者建立独立 peer 记忆

## 适用场景

- 让 OpenClaw 代理在多次会话间记住用户偏好与历史
- 群聊场景中为每个参与者维护独立记忆表示
- 将已有文件式记忆迁移到 Honcho 云端

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Honcho Memory Plugin for OpenClaw
> L5: AI-native memory with dialectic reasoning for OpenClaw. Uses Honcho's peer paradigm to build and maintain separate m

## 星数曲线

```mermaid
xychart-beta
    title "plastic-labs/openclaw-honcho 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-12-05", "2026-12-16", "2026-12-17"]
    y-axis "stars" 94 --> 98
    line [95, 96, 97, 97]
```

2026-11-18 95 → 2026-12-17 97（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `34e17af49ff1` · [字段定义](../../DATASET.md)*
