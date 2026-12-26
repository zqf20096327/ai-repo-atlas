# guigulaoshi/catbox

⭐ 94 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/guigulaoshi/catbox) · 个人维护 · 中文 README

**本地优先的 AI 工作台：同一聊天中切换多个 CLI agent**

桌面端 AI 工作台，将 Antigravity、Claude Code、Codex 及任意 ACP agent 接入同一聊天界面，切换时自动生成 handoff 使新 agent 从上一次中断处继续。每个聊天可动态生成专属 UI（行程页、时间线编辑器、打印预览），桌面程序同时作为本地服务器，支持手机或浏览器远程访问。MIT 许可、无需注册，提供 macOS/Windows 安装包与 Android APK，也可让 CLI agent 从源码安装。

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

- 同一聊天中切换 Antigravity/Claude Code/Codex 等 ACP agent，自动 handoff 上下文
- 聊天可生成专属 UI（行程页、视频时间线、打印预览），界面随 agent 运行实时刷新
- 桌面程序作为本地服务器，手机或浏览器可远程访问，支持 Tailscale 配对
- 用户可通过聊天让 agent 修改 CatBox 自身代码，先在 staging 副本测试再切换

## 适用场景

- 在多个 CLI agent 之间接力处理长任务而不丢失上下文
- 通过聊天生成旅行行程页、视频剪辑工作台等专属界面
- 在手机或浏览器上远程访问家中/办公电脑上的 AI 工作台

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L3: **CatBox: build your own AI workspace.**
> L7: - **Switch agents anytime**: Antigravity, Claude Code, Codex or any ACP agent, right in the same chat. The new one p
> L11: Free and open source (MIT), no registration, works on macOS and Windows (Linux runs in the browser), and connects f

## 星数曲线

```mermaid
xychart-beta
    title "guigulaoshi/catbox 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 20 --> 82
    line [25, 59, 68, 77]
```

2026-12-23 25 → 2026-12-26 77（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `90cb92de5e7c` · [字段定义](../../DATASET.md)*
