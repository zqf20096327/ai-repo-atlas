# jazzyalex/agent-sessions

⭐ 978 · Swift · MIT · 推送 2026-12-19 · [GitHub](https://github.com/jazzyalex/agent-sessions) · [官网](https://jazzyalex.github.io/agent-sessions/?campaign=github&ref=about-sidebar) · 个人维护

**本地优先的 macOS 应用：浏览、检索并可恢复多个 AI 编码 agent 的会话历史**

读取本机上 Codex、Claude Code、OpenCode、Cursor Agent、Antigravity 等 16 种 agent 格式的本地会话记录，提供全文搜索（短语、文件路径、会话 ID、布尔查询）、转录阅读、恢复命令复制与终端打开，以及 Quota Meter（按 5 小时/周窗口追踪配额消耗）和 Session Info（token、定价、模型历史等元数据）。索引与解析全部本地进行，不上传会话数据；通过 DMG 或 Homebrew 安装，要求 macOS 14+，MIT 许可。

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

- 跨 16 种 agent 格式的本地会话搜索与索引，含布尔查询与会话 ID 前缀
- 复制恢复命令或在 Terminal.app/iTerm2/Warp/Ghostty 中打开支持的 CLI 会话
- Quota Meter 按模型与池追踪配额消耗速率与 API 等价成本估算
- 本地索引与解析，无遥测，不重写会话文件

## 适用场景

- 找回之前在 Codex 或 Claude Code 里做过的某次修改对应的会话
- 查看各 agent 会话正在消耗的配额与 token 成本
- 从历史会话一键恢复到终端继续工作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L39: - **Find past work.** Search terms, phrases, file paths, complete session IDs, prefixes, and Boolean queries across
> L44: - **Keep transcripts on your Mac.** Agent Sessions builds its search index locally and does not upload session hist
> L54: Browse and search 16 active agent formats and legacy Droid sessions. Session Info is available for every source. Re

## 星数曲线

```mermaid
xychart-beta
    title "jazzyalex/agent-sessions 星数(近 20 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 955 --> 981
    line [957, 958, 959, 960, 964, 965, 967, 968, 967, 968, 971, 974, 976, 977, 976, 977, 978, 979, 978, 978]
```

2026-11-29 957 → 2026-12-28 978（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f7036f4fdf10` · [字段定义](../../DATASET.md)*
