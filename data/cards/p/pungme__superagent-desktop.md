# pungme/superagent-desktop

⭐ 40 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/pungme/superagent-desktop) · [官网](https://superagent.computer) · 组织维护

**给 AI 编码 agent 的开源 Mac 桌面 GUI：浏览器/iOS 模拟器/多 agent 并行**

一款免费开源的 macOS 桌面应用，为 Claude Code、OpenAI Codex 和 Google Antigravity 提供 GUI 运行环境：聊天旁边内嵌真实浏览器供 agent 驱动、iOS 模拟器画面串流进窗口、每个对话在独立的 git worktree 分支副本中工作。Conductor 主聊天可启动并调度多个 agent 并行干活，重大操作前需用户确认；配套 iPhone/iPad 应用经端到端加密的 relay 远程查看与应答。本地运行，复用用户已有的 agent 订阅，不需要 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Conductor 主聊天启动并跟踪多个 agent，各自在独立 git 分支副本上工作
- agent 驱动内嵌真实浏览器（含登录会话），操作只在其自家窗格内进行
- iOS 模拟器串流进窗口，agent 可点击、滑动并查看屏幕自行修复
- iPhone/iPad 应用经端到端加密 relay 远程查看对话并回答 agent 提问

## 适用场景

- 在一个窗口里同时跑多个编码 agent，互不冲突地并行开发
- 让 agent 操作浏览器并实时观看页面改动效果
- 开发 iOS 应用时让 agent 自己构建、运行模拟器并看屏幕修问题
- 离开电脑后用手机继续跟进 agent 的提问与进度

## 场景标签

`编码 Agent` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7:  A free, open-source Mac app for Claude Code , OpenAI Codex and Google Antigravity : a desktop GUI where your AI cod
> L72: — Claude Code, Codex or Antigravity, switchable per chat. No middleman server, no API key, no

## 星数曲线

```mermaid
xychart-beta
    title "pungme/superagent-desktop 星数(近 6 点)"
    x-axis ["2026-11-12", "2026-11-15", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-11"]
    y-axis "stars" 35 --> 41
    line [36, 37, 38, 39, 40, 40]
```

2026-11-12 36 → 2026-12-11 40（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `e88aa8b937ae` · [字段定义](../../DATASET.md)*
