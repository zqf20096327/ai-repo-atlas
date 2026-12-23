# zephyr7030/DroidBridge

⭐ 56 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/zephyr7030/DroidBridge) · 个人维护 · 中文 README

**Android 上的 MCP 服务器：让 AI 代理直接操作手机并运行定时自动化**

运行在 Android 手机上的 MCP 服务器，通过 Accessibility/Shizuku 或 root 两种版本，让 Claude、Gemini、ChatGPT 等代理读取屏幕、点击输入、管理文件、执行命令与诊断网络；代理创建的自动化任务保存在手机上按时独立运行。远程连接经内置 Tailscale、Cloudflare Tunnel（root 版）或 OpenAI 官方隧道，配对码一次性使用且可随时撤销。支持 Android 13–17，无 PC 与 ADB 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 visual/android/filesystem/command/network 等 8 类 MCP 工具，代理可直接操作手机
- 自动化任务保存在手机本地，无代理参与下按时运行
- 支持内置 Tailscale、Cloudflare Tunnel 与 ChatGPT 官方隧道三种远程连接方式
- 代理逐一配对审批、令牌仅存哈希、更新带签名校验

## 适用场景

- 用自然语言让代理在手机上设置闹钟、清理文件、排查网络
- 设定每天定时执行的手机自动化任务
- 在外通过网页版 ChatGPT 或 Claude Code 远程操作手机

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  An MCP server that runs on your Android phone, so Claude, Gemini, ChatGPT and other agents can use it.
> L44: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "zephyr7030/DroidBridge 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 25 --> 58
    line [27, 28, 30, 31, 32, 34, 36, 38, 39, 40, 43, 45, 47, 48, 49, 50, 51, 53, 55, 56]
```

2026-11-24 27 → 2026-12-23 56（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4f0233905e79` · [字段定义](../../DATASET.md)*
