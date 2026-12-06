# silverstein/minutes

⭐ 1,638 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/silverstein/minutes) · [官网](https://useminutes.app) · 个人维护

**本地优先的会议转录与记忆库，供 MCP 客户端查询**

开源的本地会议/通话/语音备忘录录制与转录工具，音频在设备上处理为用户拥有的 Markdown 文件（~/meetings/）。提供桌面应用、60 命令 CLI、34 工具的 MCP 服务器、Claude Code 插件与 TypeScript SDK 多种形态，让 Claude Code、Codex、Cursor 等 MCP 客户端检索授权共享的会议历史。转录与存储本地运行；仅当用户选择云端助手时，授权的上下文才会发送给该服务商。安装覆盖 Homebrew、Cargo 与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端转录为带 YAML frontmatter 的 Markdown，兼容 Obsidian 与 grep
- MCP 服务器提供 34 个工具，支持任意 MCP 客户端检索会议历史
- 桌面应用、CLI（60 命令）、MCP server、插件与 SDK 多种形态
- 含实时终端 Cockpit、听写设置与 Voice Live 语音交互

## 适用场景

- 本地录制并转录会议、通话与语音备忘录为 Markdown
- 让 Claude Code/Cursor 等 agent 检索自己授权共享的会议记忆
- 将会议上下文沉淀进自有的 vault 或 wiki（第二大脑）

## 场景标签

`知识库管理` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L10: Minutes is a free, open-source conversation memory app for the AI you already use. Record and transcribe meetings, 
> L118: |MCP server (34 tools)|Local meeting tools and resources for any MCP client.|MCP reference|

## 星数曲线

```mermaid
xychart-beta
    title "silverstein/minutes 星数(近 24 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1560 --> 1645
    line [1567, 1595, 1596, 1598, 1599, 1601, 1604, 1605, 1606, 1609, 1610, 1612, 1613, 1616, 1618, 1620, 1621, 1623, 1627, 1630, 1631, 1634, 1637, 1638]
```

2026-11-06 1,567 → 2026-12-06 1,638（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `50d78f3d3b4e` · [字段定义](../../DATASET.md)*
