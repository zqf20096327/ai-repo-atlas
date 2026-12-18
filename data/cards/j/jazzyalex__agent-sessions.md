# jazzyalex/agent-sessions

⭐ 974 · Swift · MIT · 推送 2026-12-16 · [GitHub](https://github.com/jazzyalex/agent-sessions) · [官网](https://jazzyalex.github.io/agent-sessions/?campaign=github&ref=about-sidebar) · 个人维护

**macOS 本地应用：浏览搜索并恢复多款 AI 编码 Agent 的会话历史**

本地优先的 macOS 应用（需 macOS 14+），聚合浏览 16 种 AI 编码 Agent（Codex、Claude Code、Cursor、Copilot CLI、OpenCode、Antigravity 等）的本地会话记录，支持布尔搜索、会话 ID 前缀匹配、复制 resume 命令到 Terminal/iTerm2/Warp/Ghostty 等终端。附 Quota Meter 跟踪各会话的配额消耗与 token 用量，Session Info 显示模型、token、按 API 价率估算的成本。索引与解析全部本地完成，不上传会话数据，无遥测；通过签名 DMG 或 Homebrew Cask 安装，经 Sparkle 更新。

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

- 跨 16 种 Agent 格式的本地会话搜索（布尔查询、会话 ID 前缀）
- Quota Meter 显示 5 小时/周配额、token 与 API 等价成本估算
- 复制 resume 命令或直接在多款终端中恢复支持的 CLI 会话
- 本地构建索引，无遥测，不上传会话历史

## 适用场景

- 找回并续接之前某个 Agent 编码会话
- 按项目或文件路径搜索历史 Agent 对话记录
- 监控各 Agent 会话的配额消耗与成本估算

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: Open source. Your session history stays on your Mac. No telemetry.
> L39: - **Find past work.** Search terms, phrases, file paths, complete session IDs, prefixes, and Boolean queries across
> L44: - **Keep transcripts on your Mac.** Agent Sessions builds its search index locally and does not upload session hist

## 星数曲线

```mermaid
xychart-beta
    title "jazzyalex/agent-sessions 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18"]
    y-axis "stars" 949 --> 976
    line [951, 952, 954, 955, 954, 953, 954, 957, 958, 959, 960, 964, 965, 967, 968, 967, 968, 971, 974]
```

2026-11-19 951 → 2026-12-18 974（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ba6f3e461031` · [字段定义](../../DATASET.md)*
