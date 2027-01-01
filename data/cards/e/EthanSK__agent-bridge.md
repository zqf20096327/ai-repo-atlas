# EthanSK/agent-bridge

⭐ 16 · JavaScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/EthanSK/agent-bridge) · [官网](https://ethansk.github.io/agent-bridge/) · 个人维护

**让多台机器上运行的 AI agent 会话通过 SSH 互发任务**

agent-bridge 通过 SSH 与本地收件箱连接不同机器上正在运行的 AI agent harness 会话，支持推送任务并接收回复、显式按 persona/别名路由、跨机 shell 命令诊断，以及全网共享的 learnings 知识库（P2P 复制）。传输层仅为 bash/ssh 加 Node 的 MCP/channel 插件，无中心服务器或云中继，配置、密钥与日志均在本机。Claude Code 与 OpenClaw 已端到端验证，Codex 4.10.0+ 双向支持，Gemini CLI/Aider 仅提供手动轮询脚手架。macOS 提供 Apple silicon 签名应用（13.5+），含菜单栏仪表盘。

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

- 基于 SSH 的点对点 agent 间消息推送，无云中继
- 统一 MCP bridge_* 工具跨 harness 共享（Claude Code/OpenClaw/Codex）
- fleet 级共享 learnings 存储，各机器 agent 可检索与写入
- macOS 菜单栏应用：配对设备、投递与命令历史、收件箱状态查看

## 适用场景

- 把任务推给另一台笔记本上正在运行的 agent 并在其上下文中得到回复
- 让常开的桌面机执行诊断、查看日志与一次性排障
- 多台机器上的不同 harness 会话协调工作而不需人工复制粘贴

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: agent-bridge connects running AI agent harness sessions across your own computers using SSH and local inboxes. Send 
> L15: - **Works across harnesses** — Claude Code and OpenClaw are tested end-to-end, with the same bridge tools shared th
> L140: - **Small transport surface** -- just bash/ssh for pairing and delivery, plus Node for the MCP/channel plugins; no

## 星数曲线

```mermaid
xychart-beta
    title "EthanSK/agent-bridge 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-14", "2026-12-30", "2027-01-01"]
    y-axis "stars" 12 --> 17
    line [13, 14, 15, 16, 16]
```

2026-12-03 13 → 2027-01-01 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9d9d7e5b7bbb` · [字段定义](../../DATASET.md)*
