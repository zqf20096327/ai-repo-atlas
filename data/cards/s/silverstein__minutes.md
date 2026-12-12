# silverstein/minutes

⭐ 1,645 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/silverstein/minutes) · [官网](https://useminutes.app) · 个人维护

**本地优先的会议转写与记录应用，供 MCP 客户端查询**

Minutes 是开源、本地优先的对话记录应用：在设备上录制并转写会议、通话、语音备忘录与口述，生成用户自有的 Markdown 文件（~/meetings/）。通过内置 MCP 服务器（37 个工具）供 Claude Code、Codex、Cursor 等客户端检索；提供桌面应用、60 命令 CLI、终端驾驶舱、SDK 与 Claude Code 插件。转写与存储本地执行，仅在用户授权时将上下文发送给云端助手。安装支持 Homebrew、Cargo 与预构建 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端转写，记录为用户自有的 Markdown + YAML frontmatter 文件
- MCP 服务器提供 37 个工具，供任意 MCP 客户端查询会议记录
- 多形态：桌面应用、CLI、终端驾驶舱、TypeScript SDK、Claude Code 插件（23 skills）
- 敏感会议默认受限保存，文本仅在用户授权时离开本机

## 适用场景

- 会议、通话与语音备忘录的本地转写与归档
- 通过 Claude Code/Cursor 等 agent 检索会议历史与承诺事项
- 与 Obsidian、Logseq、grep 等 Markdown 工具配合管理笔记

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L10: Minutes is a free, open-source conversation memory app for the AI you already use. Record and transcribe meetings, 
> L118: |MCP server (37 tools)|Local meeting tools and resources for any MCP client.|MCP reference|
> L152: - Transcription and speaker processing run on-device. Audio stays on your machine.

## 星数曲线

```mermaid
xychart-beta
    title "silverstein/minutes 星数(近 22 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1597 --> 1649
    line [1601, 1604, 1605, 1606, 1609, 1610, 1612, 1613, 1616, 1618, 1620, 1621, 1623, 1627, 1630, 1631, 1634, 1637, 1638, 1640, 1642, 1645]
```

2026-11-13 1,601 → 2026-12-12 1,645（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `ce383f6fa6b6` · [字段定义](../../DATASET.md)*
