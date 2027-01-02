# Rimagination/clab

⭐ 15 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Rimagination/clab) · [官网](https://www.clab.work/) · 个人维护 · 中文 README

**本地多 Agent 协作桌面应用：一个通讯录管理多个编码 Agent 并拉群协作**

基于 Electron 的本地桌面应用，把 Codex、Claude Code、Gemini CLI 等 16 种 Agent 统一进通讯录，支持单独会话、多人群聊 @ 派任务、会话交接、GitHub PR 反馈回流，以及「深度研究」模式分头查证并输出带出处报告。接入通道为厂商 SDK（Claude/Codex/WorkBuddy）与各 Agent 自有 CLI/ACP 协议两条路线；Agent 的登录、额度与费用由各自服务管理。支持扫码跨设备续聊，提供 Cloudflare Tunnel、自建中继、Tailscale、SSH 等连接方式，数据本地存储且无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 16 条内置 Agent 接入定义，SDK 与 CLI/ACP 双通道
- 多人群聊 @ 分派任务与会话交接
- 跨设备扫码续聊（Tunnel/中继/Tailscale/SSH 多种方式）
- 服务端内置危险命令权限门禁，无遥测模块

## 适用场景

- 在同一界面管理多个编码 Agent 的会话
- 把一个任务拆给多个 Agent 协作完成并汇总回复
- 在手机或另一台电脑上续接家中的任务进度

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L12: Clab 是一款本地多 Agent 协作桌面应用。Codex、Claude Code、Gemini CLI 等 Agent 都能出现在同一份通讯录里。打开任意一段会话就能接着聊，也可以把多个 Agent 拉进一个群，用一条消息分别
> L54: 内置接入按预设命令和安装目录探测。
> L103: |桌面壳|Electron|

## 星数曲线

```mermaid
xychart-beta
    title "Rimagination/clab 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 16
    line [3, 4, 7, 8, 12, 15, 15]
```

2026-12-04 3 → 2027-01-02 15（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b57e2c4cb5be` · [字段定义](../../DATASET.md)*
