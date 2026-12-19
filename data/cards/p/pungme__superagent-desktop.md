# pungme/superagent-desktop

⭐ 41 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/pungme/superagent-desktop) · [官网](https://superagent.computer) · 个人维护

**运行 Claude Code 等 coding agent 的开源桌面客户端**

开源（MIT）的 Mac/Windows 桌面应用，配 iPhone/iPad 伴随端：用户在一个 Conductor 聊天中描述任务，由它拆分并启动多个 agent 并行工作，每个 agent 在项目的独立 git worktree 副本上运行。自带真实浏览器面板、iOS Simulator 串流、Mac 应用自动化、手机端端到端加密问答。不自带模型，直接运行用户已有的 Claude Code、Codex 或 Antigravity 订阅，无需 API key。提供安装包下载，也可从源码构建。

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

- Conductor 单聊天调度多 agent，各自在独立 git worktree 副本工作
- 内置真实浏览器面板与 iOS Simulator 串流，agent 可点击操作并接受接管
- iPhone/iPad 伴随端通过零存储中继端到端加密连接 Mac
- 支持账户额度用尽后在同一对话内切换到下一个账户或 Codex/Gemini

## 适用场景

- 用一个对话并行管理多个 coding agent 修 bug、做功能
- 让 agent 在已登录的浏览器会话里代做表单填写等操作
- 外出时用 iPhone 回答 agent 的等待决策

## 场景标签

`编码 Agent` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L100: Everything runs locally on your Mac, on the agent subscription you already have
> L101: — Claude Code, Codex or Antigravity, switchable per chat. No middleman server, no API key, no

## 星数曲线

```mermaid
xychart-beta
    title "pungme/superagent-desktop 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-19"]
    y-axis "stars" 36 --> 41
    line [37, 38, 39, 40, 40]
```

2026-11-20 37 → 2026-12-19 40（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `127d44a159ed` · [字段定义](../../DATASET.md)*
