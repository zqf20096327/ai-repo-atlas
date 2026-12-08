# silverstein/minutes

⭐ 1,640 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/silverstein/minutes) · [官网](https://useminutes.app) · 个人维护

**本地优先的会议转录与记忆库，供 MCP 客户端查询**

用 Rust 编写的开源会议记录应用：在设备上录制并转录会议、通话、语音备忘录与口述，输出用户自有的 Markdown/YAML 文件（~/meetings/）。转录与说话人处理本地运行；仅在用户授权时将上下文发送给云端助手。提供桌面应用、60 命令的 CLI、37 工具的 MCP 服务器、23 技能的 Claude Code 插件与 TypeScript SDK，支持从 Granola 切换并导入存档。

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

- 设备端转录（基于 Parakeet），音频不离机
- 37 工具 MCP 服务器，任何 MCP 客户端可检索会议历史
- 输出本地 Markdown+YAML，兼容 Obsidian/grep
- 桌面应用、CLI（60 命令）、SDK 与 TUI 终端驾驶舱多形态

## 适用场景

- 把会议/通话/语音备忘录本地转录成可检索的 Markdown
- 让 Claude Code、Cursor 等代理查询历史会议内容
- 从 Granola/Otter 迁移并导入已有会议存档

## 场景标签

`语音识别` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L10: Minutes is a free, open-source conversation memory app for the AI you already use. Record and transcribe meetings, 
> L12: Capture, transcription, and storage run locally. If you choose a cloud AI assistant or summarizer, the meeting cont
> L152: - Transcription and speaker processing run on-device. Audio stays on your machine.

## 星数曲线

```mermaid
xychart-beta
    title "silverstein/minutes 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1591 --> 1644
    line [1595, 1596, 1598, 1599, 1601, 1604, 1605, 1606, 1609, 1610, 1612, 1613, 1616, 1618, 1620, 1621, 1623, 1627, 1630, 1631, 1634, 1637, 1638, 1640, 1640]
```

2026-11-08 1,595 → 2026-12-08 1,640（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f330dd9ae812` · [字段定义](../../DATASET.md)*
