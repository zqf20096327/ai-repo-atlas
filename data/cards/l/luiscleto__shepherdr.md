# luiscleto/shepherdr

⭐ 27 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/luiscleto/shepherdr) · 个人维护

**手机端网页界面：远程监控与操控本地 Herdr 中的编码 agent**

以 Go 编写的自托管 Web 服务，与本机 Herdr TUI 或 Herdr app 并行运行，通过私有 HTTPS 地址（如 Tailscale Serve）从手机查看 agent 状态（working/blocked/done/error）、读取并操控终端、向运行中的 agent 发送文件与快捷键。提供双向工单（agent 提问、用户答复或派任务）、文件共享（agent 调 shepherdr share）、浏览器推送通知。鉴权用 passkey，无需账号；要求本机 Herdr 0.9.0+ 且同一 OS 账户运行。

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

- 手机端查看 agent 状态并直接读写终端、发送按键与快捷键
- 双向工单：agent 用 shepherdr ticket 请求决策，用户答复或派任务
- agent 通过 shepherdr share 共享文件，支持预览与下载
- passkey 登录与设备信任管理，默认仅监听 loopback

## 适用场景

- 离开电脑时用手机查看和推进编码 agent 的工作
- agent 被阻塞时收到推送通知并远程答复其提问
- 让 agent 把生成的截图或文件分享到手机上预览

## 场景标签

 · 领域:开发者工具/agent 编排

## 证据(README 行号)

> L19: Shepherdr lets you check and control your local Herdr workspaces, terminals, and agents from your phone. It runs on
> L23: - **Agent shortcuts** — Keys and slash commands for Claude Code, Codex, Gemini, Antigravity, Grok, oh-my-pi, and op

## 星数曲线

```mermaid
xychart-beta
    title "luiscleto/shepherdr 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-07", "2026-12-25"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-11-26 25 → 2026-12-25 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `17cb98b834a7` · [字段定义](../../DATASET.md)*
