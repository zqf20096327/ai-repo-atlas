# guigulaoshi/catbox

⭐ 128 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/guigulaoshi/catbox) · 个人维护 · 中文 README

**本地优先的 AI 工作台：同一对话中随时切换多个编码 agent**

CatBox 是一个本地运行的桌面 AI 工作台，把 Antigravity、Claude Code、Codex 及任意 ACP 协议 agent 放进同一聊天界面，对话中途可切换 agent，由 CatBox 生成 handoff 让新 agent 接续上下文。每个聊天可挂载自定义 UI（行程页、视频时间线等），桌面端同时充当服务器，手机和浏览器可远程访问，支持 Tailscale 配对。依赖至少一个已登录的 CLI agent；桌面包未经 macOS 公证，首次启动需手动放行。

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

- 同一对话中切换 Antigravity、Claude Code、Codex 或任意 ACP agent，自动生成 handoff 接续上下文
- 每个聊天可生成专属 UI（行程页、时间线编辑器、打印预览等），界面随 agent 工作实时刷新
- 桌面端即本地服务器，手机/浏览器可访问，Android 提供独立 APK，可经 Tailscale 远程使用
- agent 可修改 CatBox 自身代码，先在 staging 副本测试再切换

## 适用场景

- 某个 agent 用量达到上限时，把当前对话无缝交给另一个 agent 继续
- 通过聊天规划旅行并获得带路线图和预算的行程页面
- 在手机上远程访问家里或公司电脑上的 AI 工作台
- 让 agent 为自己定制新的标签页、模板或布局

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L7: - **Switch agents anytime**: Antigravity, Claude Code, Codex or any ACP agent, right in the same chat. The new one p
> L11: Free and open source (MIT), no registration, works on macOS and Windows (Linux runs in the browser), and connects f
> L30: Once installed, it's a regular desktop app (available for both Mac and Windows). Just open it and start using it. W

## 星数曲线

```mermaid
xychart-beta
    title "guigulaoshi/catbox 星数(近 8 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 15 --> 138
    line [25, 59, 68, 77, 94, 103, 120, 128]
```

2026-12-23 25 → 2026-12-31 128（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e575df169284` · [字段定义](../../DATASET.md)*
