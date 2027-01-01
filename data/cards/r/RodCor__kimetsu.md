# RodCor/kimetsu

⭐ 17 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/RodCor/kimetsu) · 个人维护

**给 Claude Code/Codex 等编码 agent 提供本地持久记忆的旁路工具**

Kimetsu 是一个以 Rust 二进制 + 每项目单个 SQLite 文件形式存在的 agent 记忆层，通过 MCP 接入 Claude Code、Codex、Cursor、Grok Bot、Pi、OpenClaw 等宿主，也可独立在终端运行。它记录 agent 会话中的经验教训，按相关性/有用性/新鲜度打分后在下次任务前注入上下文，被引用的记忆获得提升、未用的按半衰期衰减。默认记忆管线零 LLM 调用（FTS5 + 本地嵌入 + 本地交叉编码器），离线可用、无遥测；提供 npm 与 cargo 等安装方式。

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

- 默认记忆管线零 LLM 调用：FTS5 + 本地嵌入 + 本地交叉编码器，离线可用
- 基于引用的记忆生命周期：被引用则提升，未引用按半衰期衰减并清理
- 记忆以每项目单个 SQLite 文件存储，可导出为经 PII 清洗与 Ed25519 签名的共享包
- 附 `kimetsu ask`：用本地模型从记忆生成带引用的回答

## 适用场景

- 让编码 agent 跨会话记住项目约定与失败模式，避免重复踩坑
- 新同事或新机器通过导入 brain 包快速获得项目经验
- 团队通过 Kimetsu Remote 在服务器上共享每仓库的记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: Kimetsu is a sidecar brain for your agent. One Rust binary and one SQLite file
> L22: per project, wired into Claude Code, Codex, Cursor, Grok Bot, Pi, or OpenClaw over MCP
> L26: default memory pipeline calls no LLM: storage and retrieval are local, free, and

## 星数曲线

```mermaid
xychart-beta
    title "RodCor/kimetsu 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-03 17 → 2027-01-01 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5963c48a7cd7` · [字段定义](../../DATASET.md)*
