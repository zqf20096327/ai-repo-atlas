# ypyik0669/claude-web

⭐ 82 · TypeScript · MIT · 推送 2026-11-27 · [GitHub](https://github.com/ypyik0669/claude-web) · [官网](https://psycioxyxs.my) · 个人维护 · 中文 README

**给 Claude Code 及多家 CLI agent 的可视化工作台**

将 Claude Code 等 CLI agent 从命令行搬入图形界面的工作台，提供桌面版（Windows/macOS）与本地服务器网页版两种形态，数据共享。功能覆盖会话流式输出与折叠时间线、代码 diff 审阅与 Git 提交、权限审批卡片、文件树与全局搜索、多分屏工作台、子代理运行监控（含 3D 网吧视图）、定时任务与多代理编排、手机扫码远程访问。除 Claude 外可驱动 Codex、Gemini CLI、Qwen Code、Kimi、OpenCode 等客户端。声明为非官方社区项目，需自备 Claude 订阅登录或第三方 API key。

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

- 桌面版（Windows/macOS 安装包）与网页版（Node.js 源码运行）双形态，功能一致
- 每轮会话折叠为一行摘要，Changes 面板展示 diff 并支持 stage/revert/commit
- 多 provider 模型菜单，密钥加密存储，子代理可配置更低价模型
- 自动化页含定时任务、常驻 bots、目标驱动与多代理编排，支持 Telegram/Discord/Slack/钉钉/飞书

## 适用场景

- 用图形界面管理 Claude Code 会话、审批权限和审阅代码改动
- 在一处统一驱动 Codex、Gemini CLI、Qwen 等多个 CLI agent
- 手机扫码远程查看和推进家里电脑上运行的任务
- 用 cron 定时任务和常驻 bot 让 agent 持续值守

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A visual workbench for the Claude Code CLI.** It takes Claude Code out of the command line and puts it in a graphi
> L34: |**Providers**|Each conversation can use a different provider (official account / Anthropic-compatible relay / Open
> L35: |**Multiple agents**|Besides Claude it can drive CLI agents such as Codex, Gemini, Qwen and Kimi, with the same int

## 星数曲线

```mermaid
xychart-beta
    title "ypyik0669/claude-web 星数(近 19 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30"]
    y-axis "stars" 46 --> 85
    line [53, 55, 57, 58, 59, 49, 64, 65, 67, 69, 70, 72, 73, 75, 76, 80, 81, 82, 82]
```

2026-10-28 53 → 2026-11-30 82（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8809751bf691` · [字段定义](../../DATASET.md)*
