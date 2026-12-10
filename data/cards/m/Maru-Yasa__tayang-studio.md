# Maru-Yasa/tayang-studio

⭐ 77 · TypeScript · 推送 2026-11-26 · [GitHub](https://github.com/Maru-Yasa/tayang-studio) · [官网](https://studio.tayang.app) · 个人维护

**帮创作者用自有 AI agent 自动制作动态视频的桌面应用**

面向（印尼）创作者的开源桌面应用（Tauri + React）：选题材、写脚本并处理提示，由用户已有的 AI agent（Claude Code、opencode、Gemini CLI、Codex、Antigravity CLI 或任意 ACP agent）经 ACP 协议执行实际生成，应用自身不含 AI。提供视频管理、内置/复制样式（可从 TikTok/Reels/YouTube 链接复制）、定时 Autopilot 与日历视图；数据存本地 SQLite，可选的闭源 API 仅提供登录、付费计划与在线样式。命令执行默认需用户批准。支持 macOS/Linux/Windows 安装脚本、deb/rpm/AppImage 及源码运行（Node 22+、pnpm、Rust）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自身无 AI，全部生成经 ACP 由用户已有 agent 完成
- Autopilot 按计划自动产出视频，样式可从视频链接复制
- 数据存本地 SQLite，agent 命令执行默认需用户批准
- macOS/Linux/Windows 一键安装脚本，安装后自更新

## 适用场景

- 不写提示词就让 AI agent 批量产出动态视频
- 按日历排期自动发布/备货短视频内容
- 从喜欢的短视频复制风格应用到新项目

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Tayang Studio is a free, open-source desktop app that helps Indonesian creators make motion videos without writing p
> L67: - The agent runs over ACP. Tayang has no AI of its own: every generation goes through the agent you already use.

## 星数曲线

```mermaid
xychart-beta
    title "Maru-Yasa/tayang-studio 星数(近 20 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10"]
    y-axis "stars" 27 --> 81
    line [31, 37, 41, 47, 51, 58, 59, 63, 65, 67, 69, 70, 71, 72, 71, 73, 74, 76, 77, 77]
```

2026-11-11 31 → 2026-12-10 77（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-18 · 置信度 mid · 依据 README sha `92854c546e21` · [字段定义](../../DATASET.md)*
