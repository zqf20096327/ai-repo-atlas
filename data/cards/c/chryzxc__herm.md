# chryzxc/herm

⭐ 72 · Swift · MIT · 推送 2026-12-27 · [GitHub](https://github.com/chryzxc/herm) · [官网](https://herm-desktop.vercel.app) · 个人维护

**管理 Hermes Agent 的 macOS 原生桌面客户端**

以 SwiftUI 编写的开源 macOS 菜单栏应用，为 Hermes Agent 提供本地图形客户端：通过语音或文字发起对话，多网关接入本地/远程/SSH/Cloud 后端，并排比较多个会话与代理群聊； notch 区域显示代理待审批事项与结果，支持 GitHub PR 审查、定时任务、时间线与子代理活动检查、生成图表交互、HTML/PDF 预览、语音模式与 Chromium 浏览器共享。需先安装 Hermes Agent 并在 Terminal 确认 hermes 可运行。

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

- 菜单栏客户端：语音/文字对话，notch 显示待审批与结果
- 多网关管理本地、远程、SSH、Cloud 连接与多个代理群聊
- Timeline 检查工具调用、子代理活动、文件读写关系与 PR/commit
- 语音模式支持打断、实时字幕；可与代理共享 Chromium 浏览器

## 适用场景

- 在 Mac 菜单栏随时与本地或远程的 Hermes Agent 对话
- 同时监控多个网关上的代理任务与审批请求
- 审查代理产生的 PR、commit 与测试结果
- 用语音与多个代理群聊并交接任务

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: **Herm is an open-source desktop client for Hermes Agent on Mac.** Start a chat by voice or text from the menu bar, 
> L11: Built with SwiftUI, Herm gives you a native GUI for local and remote agents. Compare chats side by side, review Git
> L23: 1. On **macOS 14 or later**, install Hermes Agent and check that `hermes` runs in Terminal for a local setup.

## 星数曲线

```mermaid
xychart-beta
    title "chryzxc/herm 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-23", "2026-12-27", "2026-12-28"]
    y-axis "stars" 56 --> 73
    line [57, 59, 62, 64, 63, 64, 65, 70, 71, 72]
```

2026-11-29 57 → 2026-12-28 72（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f5c156110afe` · [字段定义](../../DATASET.md)*
