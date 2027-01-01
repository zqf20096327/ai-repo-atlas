# futuregene/future-os

⭐ 127 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/futuregene/future-os) · [官网](https://future-os.cn) · 个人维护 · 中文 README

**跨终端/桌面/手机/IM 的统一 AI agent，Rust 内核**

以单一 Rust 二进制为内核的个人 AI agent：同一 gRPC agent 驱动终端 TUI、桌面应用、移动端（Android/iOS）、CLI 与 IM 机器人，共享会话、记忆与技能。工具执行提供文件访问审批与 OS 沙箱（macOS Seatbelt、Linux Bubblewrap、Windows 受限令牌），分 off/manual/sandbox/auto 四档。内置目标控制平面支持 24 小时以上长任务，含事件溯源状态与验证门；提供 15+ 内置技能（图像、PDF/Word 解析、网页搜索、浏览器控制等）。模型通过自带 API key、models.json 自定义端点或 FutureOS 托管登录接入。手机↔主机通道端到端加密，中继可自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 gRPC agent 驱动 TUI/桌面/移动/CLI/IM 多端，共享会话与技能
- 四级工具执行边界（off/manual/sandbox/auto）与平台沙箱（Seatbelt/Bubblewrap）
- 目标控制平面：持久目标、事件溯源状态、验证门，支持 24+ 小时长任务
- BYOK + OpenAI/Anthropic 兼容自定义端点，或托管登录自动配置密钥

## 适用场景

- 在手机上查看和接管家里/办公室桌面正在运行的 agent 会话
- 夜间启动长时研究任务，早上用手机查看验证结果
- 对不可信内容将工具执行切到沙箱或 auto 档位限制文件写入

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  One AI agent, everywhere you work.
> L5:  Terminal, desktop, mobile, and your chat apps — one Rust core, one agent.
> L24: - **One backend, every surface.** A single gRPC agent drives the terminal UI, desktop app, mobile apps, CLI, and IM

## 星数曲线

```mermaid
xychart-beta
    title "futuregene/future-os 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 118 --> 128
    line [119, 120, 121, 122, 123, 124, 125, 127]
```

2026-12-03 119 → 2027-01-01 127（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ea7abaed7fc6` · [字段定义](../../DATASET.md)*
