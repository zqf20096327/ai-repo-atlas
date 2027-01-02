# sweetheart-dev/secondphone

⭐ 25 · Java · MIT · 推送 2026-12-29 · [GitHub](https://github.com/sweetheart-dev/secondphone) · [官网](https://sweetheart-dev.github.io/secondphone/) · 组织维护

**让 AI 助手查看并操控 arm64 Android 手机的 MCP 服务器**

通过 MCP 协议向 Claude Code、Codex、ChatGPT 等客户端开放 Android 手机的控制能力：打开应用、读取屏幕、点击、输入、传输文件、回复通知。安装为一条 npx 命令的 USB 引导流程，无需 root、设置后电脑可关机（手机经中继出站连接）。内置应用黑名单（默认屏蔽支付/银行类应用）、暂停与撤销开关、端到端证书机制（私钥仅存于手机）。要求 Android 8.0+ arm64 手机与 Node.js 20+ 的 Mac/Linux 电脑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器形式接入多种 AI 客户端，OAuth 一次性授权
- 一条 npx 命令完成 USB 安装，无需 root 与常开电脑
- 应用黑名单与 Pause/Revoke 权限控制
- 手机持有密钥的加密中继，中继不解密内容

## 适用场景

- 让 Claude Code 用自然语言操作备用 Android 手机上的应用
- 让 AI 读取并代复通知消息
- 把不用的旧手机改造成 AI 可操控的设备

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Give your AI a second phone.**
> L50: In Claude Code type `/reload-plugins`, then `/mcp` → **secondphone** → **Authenticate**. In the browser page that o
> L79: Another client works too if it supports remote MCP servers with OAuth. Codes, read-only access and manual setup: do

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ce3518524d5f` · [字段定义](../../DATASET.md)*
