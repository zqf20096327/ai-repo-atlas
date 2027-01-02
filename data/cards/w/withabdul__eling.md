# withabdul/eling

⭐ 78 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/withabdul/eling) · 个人维护 · 中文 README

**为 AI 编码 agent 提供本地长期记忆的 Rust 引擎**

Eling 是一个单二进制、基于本地 SQLite 的长期记忆引擎，面向 Antigravity、Codex CLI、Cursor、OpenCode 等 MCP 客户端。写入路径不调用 AI 模型，逐字保存对话；召回时结合关键词检索、可选语义检索与实体链接，将相关内容注入提示词。规则与偏好写入简短的 AGENTS.md 供每次会话读取。提供多 agent 共享记忆、按项目隔离的团队空间、可选共享服务器、冲突检测、敏感信息掩码与永久删除。安装脚本支持 macOS/Linux/Windows，另有 Docker 镜像与 cargo 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写入零 LLM 调用的本地 SQLite 逐字账本，无账户或云服务
- 关键词 + 可选语义（本地嵌入模型）混合检索召回
- 跨 Antigravity/Codex CLI/Cursor/OpenCode/Hermes 共享统一记忆
- 规则与偏好固定到 ≤180 行的 AGENTS.md 每会话注入

## 适用场景

- 让编码 agent 在会话结束后记住我的规则与偏好
- 多个编码工具之间共享同一份项目记忆
- 团队按项目共享整理过的知识并隔离个人笔记
- 离线本地保存对话并按需检索历史决策

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: > **Long-term memory for AI coding agents.** Eling is one Rust binary with one local SQLite database. It works with
> L145: 3. **Recall what is relevant.** For each message, Eling combines keyword search, optional semantic search, and lin
> L224: Retrieval does not use an AI model. End-to-end accuracy also depends on the model that writes the answer. See Benc

## 星数曲线

```mermaid
xychart-beta
    title "withabdul/eling 星数(近 11 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 67 --> 79
    line [68, 69, 70, 71, 72, 73, 75, 76, 77, 78, 78]
```

2026-12-10 68 → 2027-01-02 78（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d74a845285ae` · [字段定义](../../DATASET.md)*
