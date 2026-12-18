# nekyialabs/resonant

⭐ 67 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/nekyialabs/resonant) · 个人维护

**自托管 Web UI：在浏览器和手机上接管 Claude Code 会话**

自托管的常驻 Web UI，驱动本机已装的 Claude Code：发现计算机上已有的会话，在浏览器或手机上继续对话，会话在其进程内保持运行。围绕聊天提供 Home 页面、定时 routines、语音留言、工作台（Diff、终端、文件、实时预览）、Git 操作（提交/推送/PR/worktrees）与多机配对。需本机已登录 Claude Code，Node.js 20.12+，Apache 2.0 许可，提供 Windows/Linux 安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在浏览器或手机上接管本机已有的 Claude Code 会话，含 MCP 服务器与插件配置
- 定时 prompts、计时器与 watcher 的 routines 机制
- 工作台提供 Diff 评论、终端、文件与实时预览，Git 提交/推送/PR/worktrees
- 语音留言：在本机监听语音并可针对用户声音调优

## 适用场景

- 从手机继续家里的 Claude Code 会话
- 为 Claude Code 设置定时任务和触发器
- 在网页上审查 Diff、跑终端并提交 PR

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12:  A self-hosted home for you and Claude: an always-on web UI for Claude Code, on your computer and your phone.
> L17: Resonant is an always-on web UI that drives Claude Code: it finds the Claude Code sessions already on your computer

## 星数曲线

```mermaid
xychart-beta
    title "nekyialabs/resonant 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-12-02", "2026-12-09", "2026-12-18"]
    y-axis "stars" 63 --> 68
    line [64, 65, 66, 67, 67]
```

2026-11-19 64 → 2026-12-18 67（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0f083fb2a8ed` · [字段定义](../../DATASET.md)*
