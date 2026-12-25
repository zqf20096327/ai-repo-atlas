# sweetheart-dev/secondphone

⭐ 20 · Java · MIT · 推送 2026-12-24 · [GitHub](https://github.com/sweetheart-dev/secondphone) · [官网](https://sweetheart-dev.github.io/secondphone/) · 组织维护 · 中文 README

**把闲置安卓手机变成 AI 助手可用的 MCP 服务器**

SecondPhone 将一部 Android 手机转换为 MCP 服务器，使 AI 助手能打开应用、读屏、点击、输入和回复消息。通过 npx 一条命令完成安装，支持 Claude Code、Codex、ChatGPT、Gemini 等多种客户端，经 OAuth 一次性授权。流量经端到端加密中继传输，私钥仅存于手机；内置应用屏蔽列表（默认屏蔽支付/银行类应用）、暂停与撤销控制，无需 root、无需 VPN 或路由器配置。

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

- 一条 npx 命令完成安装，无需 root 与 VPN
- 端到端加密中继，私钥仅存手机端
- 默认屏蔽支付/银行类应用，支持暂停与撤销
- 支持 Claude Code/Codex/ChatGPT/Gemini 等多客户端接入

## 适用场景

- 让 AI 助手代为查看通知并回复消息
- 通过对话控制手机应用执行操作（如计算器、发消息）
- 屏蔽敏感应用后把闲置手机交给 AI 使用

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Give your AI a second phone.**
> L37: npx -y github:sweetheart-dev/secondphone#v0.4.11 setup --usb --agent claude
> L60: Every AI uses the same address (Home tab → **MCP URL**) and is approved once.

## 星数曲线

```mermaid
xychart-beta
    title "sweetheart-dev/secondphone 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 14 --> 21
    line [15, 20, 20]
```

2026-12-23 15 → 2026-12-25 20（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `116817bdaf7f` · [字段定义](../../DATASET.md)*
