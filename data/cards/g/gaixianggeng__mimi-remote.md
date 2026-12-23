# gaixianggeng/mimi-remote

⭐ 121 · Swift · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/gaixianggeng/mimi-remote) · [官网](https://remote.code89757.com/) · 个人维护 · 中文 README

**在 iPhone/iPad 远程操控电脑上的 Codex、Claude Code 等 agent**

开源的移动端 agent 会话客户端：Mac/Windows/Linux 计算机上运行 agentd 网关，连接本机已登录的 Codex、Claude Code、Antigravity、DeepSeek Harness 四种运行时；手机端提供实时进度、子 agent 状态、命令审批、diff 审查与结束通知。会话数据留在本机，无 Mimi 账号与云端托管。连接走局域网、Tailscale、自托管 Tailcat，或仅限中国大陆 App Store 的付费 Mimi Relay 订阅。iOS/iPadOS 18+，宿主机需 macOS 15+/Windows 10/11/Linux 且保持在线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个应用接入四种 agent 运行时，支持多台电脑配对切换
- 实时查看回复、工具步骤、子 agent 进度，并可审批或打断运行中的 turn
- 会话与凭据留在本地，手机端不接触 agent 登录凭据
- 支持局域网、Tailscale、自托管 Tailcat 与可选 Mimi Relay 连接

## 适用场景

- 离开电脑时继续跟进编码 agent 的任务进度并回复提问
- 在手机上审批或拒绝 agent 要执行的命令
- 跨网络远程连接家中或公司的开发机

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Remote control for Codex , Claude Code , Antigravity , and DeepSeek Harness from your iPhone and iPad. Your Mac, Wi
> L17: Your agents, projects, and session history all stay on your own computer. Mimi Remote connects over a trusted local
> L24: - **One app, four agents:** switch between **Codex**, **Claude Code**, **Antigravity (`agy`)**, and **DeepSeek Harn

## 星数曲线

```mermaid
xychart-beta
    title "gaixianggeng/mimi-remote 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-23"]
    y-axis "stars" 111 --> 122
    line [112, 113, 114, 116, 117, 118, 119, 120, 121, 121]
```

2026-11-24 112 → 2026-12-23 121（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `ae412f7018f1` · [字段定义](../../DATASET.md)*
