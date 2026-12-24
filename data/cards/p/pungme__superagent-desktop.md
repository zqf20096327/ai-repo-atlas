# pungme/superagent-desktop

⭐ 41 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/pungme/superagent-desktop) · [官网](https://superagent.computer) · 组织维护

**给开发者运行的 Claude Code/Codex/Antigravity 桌面客户端**

开源的 Mac/Windows 桌面应用，为已有的 AI 编码 agent（Claude Code、Codex、Antigravity）提供工作界面：每个对话在独立的 git worktree 分支副本中运行 agent，Conductor 将一次请求拆成多个 agent 任务并跟踪其状态（需要你/工作中/等待/待检查/完成）。内置可被 agent 驱动的真实浏览器、iOS Simulator 串流视图，配套 iPhone/iPad 应用经端到端加密 relay 远程回复 agent 提问。不使用 API key，直接使用用户已有的订阅，无中间服务器。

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

- Conductor 单聊天调度多 agent，各自在独立分支副本上工作，可自动启动独立 reviewer 构建并测试
- agent 驱动内置真实浏览器（用户已登录会话），自动化仅在应用自有 pane 内进行
- iOS Simulator 以约每秒一帧串流进窗口，agent 可点按、滑动、输入
- iPhone/iPad 应用经盲 relay 端到端加密配对，远程回答 agent 的问题

## 适用场景

- 同时并行管理多个项目里的编码 agent 对话
- 让 agent 操作浏览器完成填表、点击等网页流程并实时观看
- 离开电脑时通过 iPhone 回复 agent 的确认请求

## 场景标签

`编码 Agent` `浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L93: Your agent already writes the code. Superagent gives it a place to work — and
> L104: — Claude Code, Codex or Antigravity, switchable per chat. No middleman server, no API key, no

## 星数曲线

```mermaid
xychart-beta
    title "pungme/superagent-desktop 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-20", "2026-12-24"]
    y-axis "stars" 36 --> 42
    line [37, 38, 39, 40, 41, 41]
```

2026-11-25 37 → 2026-12-24 41（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `1afd6bf128a6` · [字段定义](../../DATASET.md)*
