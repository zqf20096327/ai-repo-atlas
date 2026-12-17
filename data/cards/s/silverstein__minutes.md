# silverstein/minutes

⭐ 1,654 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/silverstein/minutes) · [官网](https://useminutes.app) · 个人维护

**本机会议录音转录工具，输出 Markdown 供 MCP 客户端查询**

本地优先的会议/通话/语音备忘录录制与转录工具，在设备上完成语音转文字，结果存为用户拥有的 Markdown 文件（~/meetings/）。提供桌面应用、60 命令的 CLI、37 工具的 MCP 服务器、Claude Code 插件（23 技能）和 TypeScript SDK 五种形态；支持实时转录面板、听写、Gemini Live 语音交互与电话语音备忘录管线。转录与说话人处理在本机运行，仅在用户授权时才把上下文发给云端助手。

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

- 设备端转录为用户拥有的 Markdown+YAML frontmatter 文件
- MCP 服务器提供 37 个工具，任意 MCP 客户端可查询会议历史
- 桌面应用、CLI、MCP、Claude Code 插件、SDK 多种形态
- 敏感会议默认 restricted，音频保留本机

## 适用场景

- 把会议记录作为本地第二大脑，让 Claude Code/Cursor 检索历史
- 在本机录制并转录通话与语音备忘录，笔记存入 Obsidian 等工具
- 通过终端实时查看转录并让 agent 提议决策

## 场景标签

`语音识别` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L10: Minutes is a free, open-source conversation memory app for the AI you already use. Record and transcribe meetings, 
> L12: Capture, transcription, and storage run locally. If you choose a cloud AI assistant or summarizer, the meeting cont
> L154: - Transcription and speaker processing run on-device. Audio stays on your machine.

## 星数曲线

```mermaid
xychart-beta
    title "silverstein/minutes 星数(近 23 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1602 --> 1658
    line [1606, 1609, 1610, 1612, 1613, 1616, 1618, 1620, 1621, 1623, 1627, 1630, 1631, 1634, 1637, 1638, 1640, 1642, 1645, 1649, 1652, 1654, 1654]
```

2026-11-18 1,606 → 2026-12-17 1,654（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `222d9852ede6` · [字段定义](../../DATASET.md)*
