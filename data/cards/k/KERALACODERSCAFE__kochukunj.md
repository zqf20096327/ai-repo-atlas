# KERALACODERSCAFE/kochukunj

⭐ 9 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/KERALACODERSCAFE/kochukunj) · [官网](https://kochukunj.com) · 个人维护

**在桌面端统一运行 Claude Code、Codex、Gemini 等多个编码 agent 的客户端**

用 Rust 与 TypeScript 编写的桌面应用，把用户已有的编码 agent CLI（Claude Code、Codex、OpenCode、GitHub Copilot CLI 等）收进一个窗口并排运行；每个 agent 有独立会话、历史与工作区文件夹。通过 Agent Client Protocol 接入任意 ACP agent，另提供 Claude Agent SDK 后端与 API provider 后端；模型列表从后端读取、可按 agent 切换。权限经策略引擎审批（allow/deny/approval/takeover），决策写入哈希链审计日志。数据存于本地 SQLite，无遥测。当前状态为 early alpha，README 预期有破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 ACP 协议 agent 与 Claude Agent SDK 后端，缺失 CLI 一键安装到应用自有目录
- 策略引擎控制工具调用权限，配备一键紧急停止与防篡改审计日志
- 约 250 个现成 MCP 服务器目录、技能（SKILL.md）导入与按 agent 的记忆
- Android 手机配对，端到端加密远程审批与聊天

## 适用场景

- 在一个窗口里并排使用多个编码 agent 并保留各自工作区
- 对 agent 的工具调用逐项审批或设规则
- 用本地模型（Ollama/LM Studio）保持全程离线运行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: KochuKunj lets you run the coding agents you already use (Claude Code, Codex, OpenCode, GitHub Copilot CLI and more
> L30: - **Bring your own CLI.** Any agent that speaks the Agent Client Protocol (ACP), plus a Claude Agent SDK backend th

## 星数曲线

```mermaid
xychart-beta
    title "KERALACODERSCAFE/kochukunj 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2026-12-31 9 → 2027-01-01 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `5d5e594b9d1c` · [字段定义](../../DATASET.md)*
