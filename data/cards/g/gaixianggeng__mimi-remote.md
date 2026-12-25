# gaixianggeng/mimi-remote

⭐ 121 · Swift · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/gaixianggeng/mimi-remote) · [官网](https://remote.code89757.com/) · 个人维护 · 中文 README

**在 iPhone/iPad 上远程控制 Codex、Claude Code 等 agent 会话**

自托管的开源移动端 agent 会话客户端：桌面主机运行 agentd 网关，把本机 Codex、Claude Code、Antigravity、DeepSeek Harness 的会话转为 iPhone/iPad 原生界面，支持实时进度、回答提问、批准/拒绝命令、查看 diff 与多机切换。连接走局域网、Tailscale、自托管 Tailcat 或可选付费 Mimi Relay；无 Mimi 账号，会话留在本机。不运行 agent 本体，仅作为会话客户端。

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

- 一个应用接入四个 agent 运行时，多台电脑配对切换
- 会话内实时回答提问、批准命令、查看 diff 与子代理进度
- QR 码配对，LAN/Tailscale/Tailcat/Relay 多种连接方式
- 无云端会话托管，数据留在自己电脑上

## 适用场景

- 离开电脑时跟进 agent 编码任务并批准命令
- 在 iPad 上以多栏工作区管理多个项目会话
- 跨网络回到家里的电脑继续未完成的 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  Remote control for Codex , Claude Code , Antigravity , and DeepSeek Harness from your iPhone and iPad. Your Mac, Wi
> L17: Your agents, projects, and session history all stay on your own computer. Mimi Remote connects over a trusted local
> L95: Mimi Remote is a session client, not a remote shell, and does not run agents on iOS. Sessions created in Codex Desk

## 星数曲线

```mermaid
xychart-beta
    title "gaixianggeng/mimi-remote 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-25"]
    y-axis "stars" 112 --> 122
    line [113, 114, 116, 117, 118, 119, 120, 121, 121]
```

2026-11-26 113 → 2026-12-25 121（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `134ed539beb7` · [字段定义](../../DATASET.md)*
