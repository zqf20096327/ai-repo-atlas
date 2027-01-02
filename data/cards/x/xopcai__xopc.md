# xopcai/xopc

⭐ 47 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/xopcai/xopc) · [官网](https://xopc.ai) · 组织维护 · 中文 README

**本地优先的个人 AI 代理中枢：托管记忆、任务交付与浏览器操作**

以本地网关（~/.xopc/）为状态中心的个人 AI 代理：内置 Ada 代理提供文本、实时语音通话与长语音转写，可把多步任务委托给后台子代理并在任务卡上核验交付物；接入 Claude Code、Codex、Antigravity 等外部编码代理并管理 Git worktree；内置浏览器支持加密凭据 Vault、实时 WebRTC 直播与一键人工接管。覆盖桌面（Electron）、移动、Web、Chrome、终端与 7 种聊天渠道，通过 Rust P2P 同步，支持本地单机、自托管 Docker 与混合云三种部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 治理式长期记忆：事实与推断分离、来源可溯、删除项 tombstone 保护
- 内置浏览器自动化：加密凭据 Vault、H.264 WebRTC 实时观看、CAPTCHAs/支付触发一键接管
- 外部编码代理接入 Claude Code/Codex/Antigravity，运行在受管 Git worktree 中并支持双向会话交接
- Rust P2P（Iroh QUIC）同步，桌面/移动/Web/Chrome/终端/7 种聊天渠道共享同一本地中枢

## 适用场景

- 把通宵或多步工作委托给后台代理，早上查看交付简报并核验结果
- 让代理执行网页登录、表单填写等流程，扫码或支付时手机一键接管
- 在手机上继续桌面上的同一对话并远程审批代理的代码修改
- 将反复出现的工作流固化成可分享的 Spaces 微应用

## 场景标签

`AI 助手` `Agent 记忆` `浏览器自动化` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6:  An open-source, local-first AI agent for work and everyday life.
> L35: **AI carries the execution. You keep the direction.**
> L87: Ada is the AI Agent built directly into xopc—no separate install or account required.

## 星数曲线

```mermaid
xychart-beta
    title "xopcai/xopc 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-17", "2026-12-23", "2026-12-26", "2027-01-02"]
    y-axis "stars" 40 --> 47
    line [41, 42, 43, 45, 46, 46]
```

2026-12-04 41 → 2027-01-02 46（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `6240306be770` · [字段定义](../../DATASET.md)*
