# guigulaoshi/catbox

⭐ 77 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/guigulaoshi/catbox) · 个人维护 · 中文 README

**本地优先的 AI 工作台：同一聊天中切换多个 CLI agent**

CatBox 是一个 MIT 许可的开源桌面应用（macOS/Windows，Linux 走浏览器），将 Antigravity、Claude Code、Codex 等 ACP 协议 agent 汇入同一聊天，切换时自动生成 handoff 让新 agent 接续上下文。每个聊天可生成专属 UI（行程页、时间线编辑器、打印预览），桌面端作为服务器运行，手机或浏览器可远程访问，Android 提供独立 APK，支持 Tailscale 配对。使用前提是本机至少装有一个已登录的 CLI agent。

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

- 同一聊天中随时切换 Antigravity/Claude Code/Codex 等 ACP agent，自动交接上下文
- 每个聊天可动态生成专属 UI，agent 工作时界面实时刷新
- 桌面端即服务器，手机/浏览器/Tailscale 远程访问，Android 有独立应用
- 可通过聊天让 agent 修改 CatBox 自身代码，经 staging 副本测试后切换

## 适用场景

- 在一个界面里管理多个订阅额度不同的 CLI agent 并互相接力
- 通过聊天生成行程页、视频时间线等随任务定制的界面
- 在手机上远程查看和操控家里/公司电脑上的 agent 任务

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L7: - **Switch agents anytime**: Antigravity, Claude Code, Codex or any ACP agent, right in the same chat. The new one p
> L29: Once installed, it's a regular desktop app (available for both Mac and Windows). Just open it and start using it. W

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c0bd144b2521` · [字段定义](../../DATASET.md)*
