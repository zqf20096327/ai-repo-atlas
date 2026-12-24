# dokyit/Trek

⭐ 38 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/dokyit/Trek) · [官网](https://trekdesktop.com) · 个人维护

**在统一收件箱运行多个编码 agent 的开源桌面端**

Trek ADE 是用 Rust + GPUI 构建的原生桌面应用，把 Claude Code、Codex、OpenCode、Cursor、Copilot 及任何 ACP agent 集中在一个收件箱里运行，支持分阶段线程审批、撤销回合、git worktree、内置终端/浏览器/编辑器、iOS 配套 App 与 Android 网页遥控。API key 与本地模型走系统钥匙串；订阅 CLI 直接调用用户已有登录，README 声明不复制或发送凭据。提供 macOS/Windows/Linux 安装包及源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个收件箱集中运行 Claude Code、Codex 等 15+ CLI agent 及任意 ACP agent
- 分阶段线程：agent 请求执行命令时在 Inbox 等待用户批准
- 按回合查看、审查或撤销改动，线程可用独立 git worktree
- iPhone/iPad 配套 App 与 Android 浏览器远程，远程审批与督导线程

## 适用场景

- 同时开多个编码 agent 线程并统一处理审批
- 把本地跑着的 agent 任务通过手机继续跟进
- 用 API key 或本地模型接入 agent 并纳入同一审批流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Trek ADE is a free, open-source native desktop app that runs your coding agents from one inbox.
> L141: Trek drives each vendor's own CLI, so your subscriptions work as they do in the terminal. Trek never copies or sen
> L172:  Ollama

## 星数曲线

```mermaid
xychart-beta
    title "dokyit/Trek 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-24"]
    y-axis "stars" 18 --> 39
    line [19, 28, 29, 31, 32, 34, 35, 36, 38, 38]
```

2026-11-30 19 → 2026-12-24 38（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8aa82dbad985` · [字段定义](../../DATASET.md)*
