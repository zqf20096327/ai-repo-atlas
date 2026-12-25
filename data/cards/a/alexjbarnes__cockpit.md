# alexjbarnes/cockpit

⭐ 19 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/alexjbarnes/cockpit) · 个人维护

**Claude Code 的网页 UI：多设备并行会话与定时任务**

在服务器上运行真实的 Claude Code CLI，提供网页界面进行多会话并行管理：会话在关闭浏览器后继续运行，可从手机等任意设备接续。功能包括标签分屏视图（聊天/diff/文件/终端）、模型中途切换、成本与速度统计、看板式 issue 跟踪、工作流（规划/构建/检查各由不同 agent 承担）、计划评审、定时任务、PR 审查与 Git 操作。要求 Node.js、已登录的 Claude Code CLI；PR 审查还需 GitHub CLI。Windows 未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在服务器上驱动真实 Claude Code CLI（Stream/PTY 两种模式），非重新实现
- 支持任意模型：OpenRouter、DeepSeek、Groq、Gemini、NVIDIA NIM 及自定义 Anthropic 兼容端点
- 定时任务与工作流：按状态变化或计划触发，各有独立模型、工具与时间预算
- 手机端安装为应用，通过 Telegram/ntfy/web push 接收通知并审批

## 适用场景

- 在手机或平板上远程操控家里的 Claude Code 会话
- 用看板管理工作流，让多个 agent 按状态自动处理 issue
- 定时运行无人值守任务并将结果推送到手机
- 在网页中并排查看 diff 与聊天完成 PR 审查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A web UI for Claude Code that frees it from your terminal.
> L7: Cockpit runs the real Claude Code CLI on a server, which can be your laptop or a box at home. Sessions keep going wh
> L14: - **Any model.** Claude, or any model on OpenRouter (free ones included), OpenCode Zen and Go, DeepSeek, Groq, Gemi

## 星数曲线

```mermaid
xychart-beta
    title "alexjbarnes/cockpit 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-25"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-26 18 → 2026-12-25 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c284a9628375` · [字段定义](../../DATASET.md)*
