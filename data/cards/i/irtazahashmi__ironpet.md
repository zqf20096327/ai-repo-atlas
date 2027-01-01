# irtazahashmi/ironpet

⭐ 17 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/irtazahashmi/ironpet) · [官网](https://ironpet.ai) · 个人维护

**Mac/iPhone/Watch 上监控与审批编码 agent 的桌面伴侣应用**

面向使用 Claude Code、Cursor、Codex、Gemini CLI 等编码 agent 的开发者：通过 hooks 读取 agent 会话状态，以 Allow/Deny 形式在 Mac、iPhone 与 Apple Watch 上审批编辑与命令；提供基于 ACP 的对话、本地语音模型语音交互、设备端说话人分离的会议记录、本地记忆页面与日志回顾。数据留在本地，无自有 API key，依赖用户已有的 agent 登录或自带 API key。macOS 14+ 提供 brew 安装与源码构建，iPhone/iOS 17+ 从 App Store 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 hooks 与 ACP 协议监控并审批多个编码 agent 会话
- 本地语音模型语音交互（⌃⇧V 或 "Hey Ghost"）
- 设备端说话人分离的会议记录与本地 Memory/Journal
- iPhone/Apple Watch 经 Wi-Fi 或 Tailscale 配对远程审批

## 适用场景

- 在手机/手表上远程批准或拒绝 agent 的命令
- 集中查看多个编码 agent 的会话状态与 CI/PR 告警
- 本地记录会议并生成每日/每周工作回顾

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: Free, open-source companion for Claude Code, Cursor, Codex, and Gemini CLI. Ghost, a chibi direwolf floating beside
> L25: - **Watch and approve coding agents.** Claude Code, Cursor, Codex, Gemini CLI, GitHub Copilot, and Pi report live s
> L76:     Cursor[Cursor IDE / CLI] -- hooks --> Hook[~/.ironpet/bin/ironpet-hook]

## 星数曲线

```mermaid
xychart-beta
    title "irtazahashmi/ironpet 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-21 15 → 2027-01-01 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `76a761ef7be7` · [字段定义](../../DATASET.md)*
