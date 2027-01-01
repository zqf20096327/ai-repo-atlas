# gaixianggeng/mimi-remote

⭐ 121 · Swift · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/gaixianggeng/mimi-remote) · [官网](https://remote.code89757.com/) · 组织维护 · 中文 README

**用 iPhone/iPad 远程掌控本机 Codex、Claude Code 等 coding agent 会话**

由 iOS/iPadOS 客户端与桌面 host（agentd 网关）组成：手机端实时查看 agent 的回复、工具步骤、子代理进度与 diff，回答提问、批准/拒绝命令、排队下一条提示或中断当前回合。支持 Codex、Claude Code、Antigravity、DeepSeek Harness 四种运行时及多主机切换。连接走局域网、Tailscale、自托管 Tailcat 或可选付费 Mimi Relay；无云账户，会话保存在用户自己的电脑上。要求 iOS/iPadOS 18+ 与 macOS 15+/Windows 10/11/Linux 主机。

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

- 一个应用接入四种 agent 运行时（Codex/Claude Code/Antigravity/DeepSeek Harness）
- 手机端审批命令、回答提问、查看 diff 与子代理进度
- QR 码配对，多电脑凭证管理，锁屏回合结束通知
- 局域网/Tailscale/自托管 Tailcat 连接免费，无云账户与会话托管

## 适用场景

- 离开工位时在手机上继续跟进电脑上的编码 agent 会话
- 在手机上审批或拒绝 agent 提议执行的命令
- 在 iPad 多栏工作区同时管理多个项目与活跃会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Remote control for Codex , Claude Code , Antigravity , and DeepSeek Harness from your iPhone and iPad. Your Mac, Wi
> L92: `agentd` on your computer authenticates the app and routes requests to the selected runtime. There is no Mimi accou

## 星数曲线

```mermaid
xychart-beta
    title "gaixianggeng/mimi-remote 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-19", "2027-01-01"]
    y-axis "stars" 115 --> 122
    line [116, 117, 118, 119, 120, 121, 121]
```

2026-12-02 116 → 2027-01-01 121（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a1f9ba59f0a6` · [字段定义](../../DATASET.md)*
