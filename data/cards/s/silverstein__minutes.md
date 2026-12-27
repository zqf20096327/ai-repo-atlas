# silverstein/minutes

⭐ 1,661 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/silverstein/minutes) · [官网](https://useminutes.app) · 个人维护

**本机转录会议与语音备忘录，供 MCP 客户端查询的本地记忆应用**

Rust 编写的本地优先会话记录应用：在本机录制并转录会议、通话、语音备忘录与口述，输出存放在 ~/meetings/ 的 Markdown+YAML 文件，供 Claude Code、Codex、Cursor 及任意 MCP 客户端通过 MCP 服务器（37 个工具）检索。转录默认本地运行（含 Parakeet 语音识别），远程批量转录与云端 AI 摘要需显式授权。提供桌面应用、60 命令的 CLI、终端驾驶舱（TUI）、Claude Code 插件（23 技能）与 TypeScript SDK。macOS 走 brew，Linux x86-64 有预构建 CLI 与源码构建。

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

- 设备端转录，输出用户自有的 Markdown+YAML 文件，兼容 Obsidian/grep
- MCP 服务器提供 37 个工具，适配任意 MCP 客户端
- 桌面应用 + CLI（60 命令）+ 终端 TUI + Claude Code 插件（23 技能）+ TypeScript SDK 多形态
- 敏感会议默认 restricted，音频保留本机，云端发送需授权

## 适用场景

- 把会议记录作为本地第二大脑，让 Claude Code/Cursor 检索历史上下文
- 在设备端转录会议与通话，音频不出本机
- 用 minutes room 在终端里开 agent 工作房间记录实时笔记
- 从 Granola/Otter 迁移并导入归档

## 场景标签

`知识库管理` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L10: Minutes is a free, open-source conversation memory app for the AI you already use. Record and transcribe meetings, 
> L12: Capture and storage run locally, and transcription is local by default. Explicitly opting in to remote batch transc

## 星数曲线

```mermaid
xychart-beta
    title "silverstein/minutes 星数(近 19 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-27"]
    y-axis "stars" 1617 --> 1665
    line [1621, 1623, 1627, 1630, 1631, 1634, 1637, 1638, 1640, 1642, 1645, 1649, 1652, 1654, 1657, 1661, 1660, 1661, 1661]
```

2026-11-28 1,621 → 2026-12-27 1,661（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `38cf9236c94c` · [字段定义](../../DATASET.md)*
