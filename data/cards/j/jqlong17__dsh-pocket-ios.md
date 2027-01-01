# jqlong17/dsh-pocket-ios

⭐ 12 · Swift · MIT · 推送 2026-12-29 · [GitHub](https://github.com/jqlong17/dsh-pocket-ios) · [官网](https://pobbot.com) · 个人维护 · 中文 README

**iOS 客户端+桥接插件：手机远程查看与操控本机 AI 编程 Agent**

由原生 SwiftUI iOS 客户端与开源跨平台桥接插件组成，用于在 iPhone/iPad 上远程查看会话、审阅 Diff、发送指令并接收本地 AI 编程 Agent 的输出。原生支持 DeepSeek Harness（DSH），并通过 ACP（Agent Client Protocol）桥接 Claude Code、Codex、Gemini CLI、Antigravity。连接提供 Pocket E2EE 中继（AES-256-GCM）、局域网、Cloudflare、Tailscale、EasyTier 五种方式与自动选路；扫码配对、凭证存 Keychain、BGAppRefreshTask 本地提醒（无厂商推送服务器，提醒可能延迟）。核心功能免费，Pro 一次买断解锁多主机与 ACP 桥接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 E2EE 加密中继，免 VPN/组网软件，扫码即连
- 经 ACP 协议桥接 Claude Code/Codex/Gemini CLI/Antigravity 等本地 Agent
- 多通道自动选路：局域网 > Tailscale/直连 > 加密中继
- 后台完成提醒不依赖远程推送与厂商服务器

## 适用场景

- 离开工位后用手机查看和继续本地 AI 编程会话
- 一台手机同时管理多台电脑/云服务器上的 Agent
- 不想配置端口转发或 VPN 的远程访问场景

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: 把 **DeepSeek Harness（DSH）** 及主流本机 AI 编程 Agent（**Antigravity、Claude Code、OpenAI Codex、Gemini CLI**）装进口袋——原生 SwiftUI 的
> L120: ## 连接 Claude Code / Codex / Antigravity（通用 ACP 桥接）
> L122: 除原生支持 DSH 外，也支持通过标准 **ACP（Agent Client Protocol）** 直连电脑上运行的本地 AI 编程 Agent（包括 **Claude Code、Codex、Gemini CLI、Google

## 星数曲线

```mermaid
xychart-beta
    title "jqlong17/dsh-pocket-ios 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 13
    line [10, 12, 12]
```

2026-12-27 10 → 2027-01-01 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7eff5f722d4c` · [字段定义](../../DATASET.md)*
