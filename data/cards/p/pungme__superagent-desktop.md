# pungme/superagent-desktop

⭐ 48 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/pungme/superagent-desktop) · [官网](https://superagent.computer) · 个人维护

**运行 Claude Code/Codex 的 Mac 开源桌面客户端与多 Agent 协作界面**

开源桌面应用（Mac/Windows/iPhone），在单一聊天界面中运行用户已有的 Claude Code、Codex、Antigravity 订阅，无需 API key。Conductor 机制把请求拆分为多个 agent，各在独立 git worktree 分支副本中工作，提供状态卡片、决策按钮、独立审查与合并前确认。内置真实浏览器面板、iOS Simulator 串流、Mac 应用操控与端到端加密的手机中继。限制：仅 macOS/Windows，依赖用户已有的 agent 订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个聊天调度多 agent，每个 agent 在独立 git 分支副本中工作
- 内置真实浏览器与登录会话，agent 可代为操作并随时接管
- iOS Simulator 串流进窗口，agent 可构建并查看修复
- iPhone/iPad 配对远程回答 agent 提问，端到端加密中继

## 适用场景

- 并行管理多个项目的 coding agent 会话
- 让 agent 在浏览器里代办表单等日常操作
- 离开电脑时用手机继续跟进 agent 的工作

## 场景标签

`多智能体` `编码 Agent` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Tell one chat what you want. A team of AI agents does the work side by side, checks it, and only asks you when it m
> L104: — Claude Code, Codex or Antigravity, switchable per chat. No middleman server, no API key, no

## 星数曲线

```mermaid
xychart-beta
    title "pungme/superagent-desktop 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-20", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 39 --> 48
    line [40, 41, 46, 47, 47]
```

2026-12-03 40 → 2027-01-02 47（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `f2e8a4125da3` · [字段定义](../../DATASET.md)*
