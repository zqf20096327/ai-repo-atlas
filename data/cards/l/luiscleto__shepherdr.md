# luiscleto/shepherdr

⭐ 28 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/luiscleto/shepherdr) · 个人维护

**手机端 Web 界面：远程监控与控制本地 Herdr 的 AI 编码 agent**

Shepherdr 是 Herdr 的手机友好 Web 前端，在本机与 Herdr TUI 或 Herdr app 并行运行，通过私有 HTTPS 地址（如 Tailscale Serve）从手机查看 agent 状态（working/blocked/done 等）、读取并操作终端（内置 bloodterm 触屏终端）、收发文件与双向工单。安全机制包括 passkey 登录、设备信任、仅监听 loopback。要求本机运行 Herdr 0.9.0+ 并在 PATH 中提供 herdr CLI；通过发布归档、go install 或源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 触屏终端直接读取输出、发送文本/快捷键并传文件
- 为 Claude Code、Codex、Gemini、Grok 等提供 agent 快捷键与斜杠命令
- 双向工单：回答 agent 提问、下发任务、按项目分组
- passkey 登录与设备信任，仅 loopback 私有部署

## 适用场景

- 在手机上查看并控制本地运行的编码 agent
- agent 被阻塞或完成时收到推送通知并跳转终端
- 让 agent 通过 shepherdr share 分享生成文件供预览下载

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: Shepherdr lets you check and control your local Herdr workspaces, terminals, and agents from your phone. It runs on
> L23: - **Agent shortcuts** — Keys and slash commands for Claude Code, Codex, Gemini, Antigravity, Grok, oh-my-pi, and op

## 星数曲线

```mermaid
xychart-beta
    title "luiscleto/shepherdr 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-27", "2027-01-02"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-12-04 26 → 2027-01-02 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a5ece831941d` · [字段定义](../../DATASET.md)*
