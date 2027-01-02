# guigulaoshi/catbox

⭐ 134 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/guigulaoshi/catbox) · 个人维护 · 中文 README

**本地优先的 AI 工作台：同一会话切换多个 CLI agent**

CatBox 是一个本地运行的桌面 AI 工作台，通过已登录的 CLI agent（Claude Code、Codex、Antigravity 或任意 ACP agent）执行工作，支持在同一聊天中途切换 agent 并自动生成上下文交接。每个聊天可生成专属界面（行程页、时间线编辑器、打印预览），聊天记录与模板存于本地目录。桌面应用即服务器，可从手机或浏览器访问，Android 提供安装包。MIT 许可，无注册。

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

- 同一聊天中切换 Antigravity / Claude Code / Codex 等 ACP agent，自动生成交接上下文
- 每个聊天可长出专属 UI，界面随 agent 工作实时刷新
- 桌面应用内建服务器，手机与浏览器可远程访问，支持 Tailscale 配对
- 通过对话让 agent 修改 CatBox 自身代码，先在 staging 副本测试

## 适用场景

- 某个 CLI agent 遇到用量限制时，在会话中途换用另一个 agent 继续任务
- 从手机或另一台电脑访问家中/公司机器上的聊天与任务
- 为旅行规划、视频剪辑等场景定制专属聊天界面
- 安装他人发布的模板与技能扩展工作台

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L3: **CatBox: build your own AI workspace.**
> L7: - **Switch agents anytime**: Antigravity, Claude Code, Codex or any ACP agent, right in the same chat. The new one p
> L17: First install and sign in to at least one CLI agent (Claude Code, Codex or Antigravity CLI); CatBox does its work t

## 星数曲线

```mermaid
xychart-beta
    title "guigulaoshi/catbox 星数(近 10 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 144
    line [25, 59, 68, 77, 94, 103, 120, 128, 134, 134]
```

2026-12-23 25 → 2027-01-02 134（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d0316078e81d` · [字段定义](../../DATASET.md)*
