# asale-ai/asale

⭐ 24 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/asale-ai/asale) · [官网](https://asale.ai) · 组织维护

**桌面客户端：出售闲置订阅配额，撞限时代买他人额度**

Asale 代币共享网络的桌面客户端（Rust/Tauri），买卖集成在同一应用。卖方将 Claude Pro/Max、ChatGPT/Codex、Gemini、Kimi、Grok 订阅的闲置额度挂上市场，按账户设每日出售上限；买方将本地 Claude Code/Codex/Gemini CLI 配置切换至 Asale 端点，并自动备份原配置。平台只做匹配、转发与计费，每分钟以 USDT (TRC20) 结算；凭证存本机系统钥匙串，服务器仅存引用。提供 macOS/Windows/Linux 安装包与无桌面环境的 web 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种订阅源（Claude/ChatGPT/Gemini/Kimi/Grok）均可接入并出售
- 买方配置自动切换与还原，原文件备份可随时回到官方端点
- 凭证仅存 OS keychain，服务器只存引用；买卖双方记录可交叉核对平台费率
- 无桌面机器可装 web 模式，经 SSH 隧道访问同一 UI

## 适用场景

- 把订阅窗口内用不完的额度挂市场换取 USDT
- 撞到速率限制时切换到他人闲置额度继续使用 CLI
- 按已用/买/卖三轴查看用量热图并设置保留额度的出售上限

## 场景标签

 · 领域:LLM 基础设施/配额共享网络

## 证据(README 行号)

> L39: This repository is the **desktop client** — selling and buying both live in this one app.
> L51: platform API key can be connected separately. On the buying side, config switching covers
> L73: The client detects which tools are installed (Claude Code / Codex / Gemini CLI) and gives

## 星数曲线

```mermaid
xychart-beta
    title "asale-ai/asale 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-23", "2026-12-24"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 24]
```

2026-11-25 22 → 2026-12-24 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `36d27678ae75` · [字段定义](../../DATASET.md)*
