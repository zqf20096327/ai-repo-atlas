# jazzyalex/agent-sessions

⭐ 971 · Swift · MIT · 推送 2026-12-11 · [GitHub](https://github.com/jazzyalex/agent-sessions) · [官网](https://jazzyalex.github.io/agent-sessions/?campaign=github&ref=about-sidebar) · 个人维护

**macOS 本地浏览检索并恢复多家 AI 编码 agent 会话历史的工具**

本地优先的 macOS 应用，读取并索引 Codex、Claude Code、Cursor Agent、Copilot CLI、Antigravity 等 16 种 agent 的本地会话记录，支持全文检索（词组/文件路径/会话 ID/布尔查询）、转录阅读、复制 resume 命令在终端恢复会话。附带 Quota Meter 跟踪各活跃会话的配额消耗与 API 等价费用估算，Session Info 面板展示模型、token 与定价明细。索引与搜索全部在本地完成，无遥测；需要 macOS 14+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 16 种 agent 格式的本地会话检索与转录浏览
- 复制 resume 命令或直接在 Terminal/iTerm2/Warp/Ghostty 中恢复会话
- Quota Meter 按 5 小时/周窗口跟踪 Codex、Claude、Antigravity 会话的配额消耗
- 本地构建索引，不上传会话历史，无遥测

## 适用场景

- 找回并恢复之前某个 AI 编码 agent 的历史会话
- 按项目或文件路径搜索分散在多个 agent 里的历史对话
- 监控各活跃会话的配额与 token 消耗速度

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L39: - **Find past work.** Search terms, phrases, file paths, complete session IDs, prefixes, and Boolean queries across
> L44: - **Keep transcripts on your Mac.** Agent Sessions builds its search index locally and does not upload session hist
> L54: Browse and search 16 active agent formats and legacy Droid sessions. Session Info is available for every source. Re

## 星数曲线

```mermaid
xychart-beta
    title "jazzyalex/agent-sessions 星数(近 21 点)"
    x-axis ["2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 946 --> 973
    line [948, 949, 951, 952, 954, 955, 954, 953, 954, 957, 958, 959, 960, 964, 965, 967, 968, 967, 968, 971, 971]
```

2026-11-15 948 → 2026-12-14 971（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `7bf3a1314816` · [字段定义](../../DATASET.md)*
