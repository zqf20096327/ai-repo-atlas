# sweetheart-dev/secondphone

⭐ 25 · Java · MIT · 推送 2026-12-29 · [GitHub](https://github.com/sweetheart-dev/secondphone) · [官网](https://sweetheart-dev.github.io/secondphone/) · 个人维护

**让 AI agent 通过 MCP 查看并控制真实 Android 手机**

开源 Android MCP 服务器：将一台 Android 手机接入 Claude Code、Codex、ChatGPT 等 MCP 客户端，AI 可打开应用、读取屏幕、点击、输入并回复通知。通过 USB 一条命令完成安装（npx），无需 root、无需电脑常驻运行；手机主动外呼经中继转发，仅手机持有私钥。内置应用屏蔽清单（默认屏蔽支付/银行类应用）、暂停/撤销控制，要求 Android 9+ arm64 手机与 Node.js 20+ 电脑。源自 DroidPod（MIT）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 npx 命令完成 USB 安装，无需 root、无需电脑常驻
- AI 可打开应用、读屏、点击、输入并回复通知
- 应用屏蔽清单与 Pause/Revoke 控制机制
- 端到端加密中继：私钥仅存于手机

## 适用场景

- 让 Claude Code 代为操作手机上的应用与消息回复
- 用备用手机给 AI agent 提供真实的移动端操作环境
- 通过屏蔽清单限定 AI 不可触碰的支付与银行应用

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4: Your AI opens apps, reads the screen, taps, types and replies on an Android phone you choose.
> L37: npx -y github:sweetheart-dev/secondphone#v0.4.17 setup --usb --agent claude

## 星数曲线

```mermaid
xychart-beta
    title "sweetheart-dev/secondphone 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 25
    line [15, 20, 22, 23, 24, 24]
```

2026-12-23 15 → 2027-01-02 24（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9c04bd0ce4af` · [字段定义](../../DATASET.md)*
