# ccygod/evolving-profile

⭐ 55 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ccygod/evolving-profile) · [官网](https://ccygod.github.io/evolving-profile/) · 个人维护 · 中文 README

**本地优先的 AI Agent 记忆系统：跨 6+ 主机共享持久记忆**

Evolving Profile 是一个本地运行的记忆系统，为 AI Agent 提供 7 个组合能力：Master Router、5 维条件偏好、三层场景摘要、实体图、分层检索、Agent 过程记忆与可视化追踪。通过 stdio MCP 服务器接入 Claude Code、Claude Desktop、Codex、Trae 等主机，同一本地记忆库可被多个主机读写。要求 Python 3.11+、Node.js 20.9+ 与 PostgreSQL+pgvector，提供 Web 控制台查看记忆星座图与 Prompt 路径。基准数字为作者自测，需自行复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个记忆组合：Master Router、5D 条件偏好、实体图、分层 Recall/Research 等
- 单一本地记忆库同时供 Codex、Claude Code/Desktop、Trae、豆包工作台等 6+ 主机使用
- Web 控制台提供双主题记忆星座图与 0.5s Prompt Journey 路径图
- 内置可复现基准脚本与 PersonaMem-32K/LongMemEval-S 评测 runner

## 适用场景

- 让多个 AI 编码助手共享同一份长期记忆与偏好
- 为 Agent 记录失败修复经验，避免重复踩坑
- 本地保存记忆数据，不上传云端
- 排查记忆注入路径与 token 消耗

## 场景标签

`Agent 记忆` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L72: One local Bank can be fed and queried simultaneously by **Codex**, **Claude Code CLI**, **Claude Desktop (Cowork/lo
> L103: - **Live-Reloading MCP Server**: Stdio MCP adapter fingerprints its own source and reloads in place via `exec` wit

## 星数曲线

```mermaid
xychart-beta
    title "ccygod/evolving-profile 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-07"]
    y-axis "stars" 48 --> 56
    line [49, 54, 55]
```

2026-11-30 49 → 2026-12-07 55（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `73ea5f50749d` · [字段定义](../../DATASET.md)*
