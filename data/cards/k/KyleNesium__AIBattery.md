# KyleNesium/AIBattery

⭐ 26 · Swift · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/KyleNesium/AIBattery) · [官网](https://aibattery.dev) · 个人维护

**macOS 菜单栏显示 Claude Code 与 Codex 用量、限额与上下文健康**

macOS 菜单栏工具，聚合 Claude Code 与 OpenAI Codex 账号的速率限制、上下文窗口占用与 token 用量，支持每家最多 3 个账号并列显示。数据来源为本地 JSONL 会话日志（~/.claude、~/.codex）与官方用量接口，声明不读取消息内容、不写入工具文件；OAuth 刷新令牌存于 macOS Keychain。提供 Homebrew cask、ZIP 快速安装、DMG 与源码构建四种安装方式，要求 macOS 13+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账号总览：最多 3 个 Claude 账号 + 3 个 Codex 账号并列
- 读取本地 JSONL 会话日志统计 token 与上下文健康，声明不读消息内容
- API 等价成本折算：按各家公布的每百万 token 费率估算
- 限额与供应商状态页告警通知

## 适用场景

- 同时管理多个 Claude/Codex 订阅账号的用量
- 监控 5 小时/7 天速率窗口，避免被限流
- 按项目查看 token 花费与上下文占用趋势

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L9: Rate limits, context health and token usage for Claude Code **and** OpenAI Codex, every account on one screen, alway
> L96: A minimal API fetch reads Claude Code account metadata for 5-hour and 7-day usage; Codex accounts read the ChatGPT 

## 星数曲线

```mermaid
xychart-beta
    title "KyleNesium/AIBattery 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-30", "2026-12-20"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-21 25 → 2026-12-20 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a0019b4c4cb7` · [字段定义](../../DATASET.md)*
