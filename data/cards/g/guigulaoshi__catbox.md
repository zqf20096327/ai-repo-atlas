# guigulaoshi/catbox

⭐ 134 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/guigulaoshi/catbox) · 个人维护 · 中文 README

**本地优先的桌面 AI 工作台：同一会话切换多个 CLI agent**

一个桌面端 AI 工作台应用，可在同一聊天中随时切换 Antigravity、Claude Code、Codex 等 ACP 协议 agent，切换时自动生成上下文交接。每个聊天可生长出专属 UI（行程页、时间线编辑器、打印预览），桌面端同时作为本地服务器，可从手机或浏览器访问，支持 Android APK 配对与 Tailscale 远程连接。依赖至少一个已登录的 CLI agent；macOS 构建未经公证，需手动放行。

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

- 同一聊天中切换 Antigravity / Claude Code / Codex 等 ACP agent，自动交接上下文
- 聊天可生成专属界面：行程路线图、视频时间线、打印预览
- 桌面端即本地服务器，手机/浏览器可访问，支持 Tailscale 配对
- agent 可修改 CatBox 自身代码，先在 staging 副本测试再切换

## 适用场景

- 一个 agent 遇到用量限制时换另一个接着干活
- 在手机上查看和操控家里电脑上的 AI 工作台
- 通过聊天生成旅行计划页、视频剪辑界面等专属 UI

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L3: **CatBox: build your own AI workspace.**
> L7: - **Switch agents anytime**: Antigravity, Claude Code, Codex or any ACP agent, right in the same chat. The new one p
> L62: The desktop app is a server running on your own computer. As long as CatBox is open, you can access it from your ph

## 星数曲线

```mermaid
xychart-beta
    title "guigulaoshi/catbox 星数(近 9 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 15 --> 144
    line [25, 59, 68, 77, 94, 103, 120, 128, 134]
```

2026-12-23 25 → 2027-01-01 134（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `078b269666d1` · [字段定义](../../DATASET.md)*
