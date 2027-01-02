# tommy0103/obelisk

⭐ 1,190 · JavaScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/tommy0103/obelisk) · [官网](https://obelisk.antinomie.org) · 个人维护 · 中文 README

**为编码 agent 提供跨机器可查询的会话历史与记忆存档**

本地优先的编码 agent 记忆与多机存档工具：把 17 种 harness（Claude Code、Codex、GitHub Copilot、DeepSeek Harness、Devin 等）的会话转录索引进统一 SQLite+FTS5 存储，支持经 Tailscale 或 LAN 在多台机器间同步，任何 agent 可通过 /obelisk 提问以毫秒级 JS/SQL 查询历史会话，并可注册需人工批准的持久记忆。另提供 trace 无损导出/转换/导入（USF v1、Harbor ATIF 1.8、HF STS）与 Electron 桌面查看器。CLI 需 Node.js 22.13+，桌面端提供 macOS/Linux 预编译包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 17 种 harness 的会话索引进统一 SQLite+FTS5 存储
- 多机同步：headless obelisk serve + 后台 daemon，经 Tailscale/LAN
- agent 检索与持久记忆：/obelisk 查询、--attune 注册人工批准的记忆
- 无损 trace 导出/转换/导入与浏览器内 trace 查看器

## 适用场景

- 让编码 agent 回答关于历史会话的问题，如上次 bug 改了哪些文件
- 在多台机器上共享同一份 agent 会话历史
- 导出并检视 agent 会话轨迹，或在桌面端浏览会话与活动统计

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: Local-first coding-agent memory and multi-machine session archive — index 17 harnesses into one SQLite store, sync a
> L20: - **Agent retrieval & memory** — give any coding agent `/obelisk <question>` to
> L21:  run millisecond JS/SQL queries over past sessions and maintain human-approved

## 星数曲线

```mermaid
xychart-beta
    title "tommy0103/obelisk 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 954 --> 1211
    line [975, 981, 984, 985, 992, 994, 995, 1000, 1002, 1010, 1012, 1020, 1025, 1030, 1032, 1035, 1039, 1042, 1046, 1048, 1182, 1190, 1190]
```

2026-12-03 975 → 2027-01-02 1,190（+215）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b0489f911c34` · [字段定义](../../DATASET.md)*
