# betoxf/Usagebar

⭐ 25 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/betoxf/Usagebar) · [官网](https://bullfighterstudio.com/usagebar) · 个人维护

**在 macOS 菜单栏显示 Claude Code/Codex/Cursor 等用量上限**

原生 Swift 编写的 macOS 菜单栏应用，读取本机已有的 Claude Code、Codex、Cursor、Kimi Code、z.ai、Qwen、Antigravity 登录凭据，向各服务商请求 5 小时窗口、周上限及重置时间并渲染为菜单栏图标与面板；DeepSeek 显示预付费余额。无需账号、无遥测、无中间服务器，凭据本地发现，也可在应用内登录。仅支持 macOS 14+，无 CLI 或 API，Windows/Linux 版在 desktop/ 开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地凭据自动发现：复用 Claude Code/Codex/Cursor/Kimi Code/z.ai/DeepSeek 已有登录
- 一个菜单栏图标聚合多服务商用量、计量条与重置时间
- 支持通过 Claude Code/Codex/Cursor Agent 等编程代理发出安装指令
- 无账号、无遥测、无中间后端的本地直连架构

## 适用场景

- 编码时随时查看 Claude Code 5 小时窗口和周上限还剩多少
- 在菜单栏轮播或切换显示多个 AI 工具的用量
- 查看 DeepSeek API 余额

## 场景标签

 · 领域:开发者工具/AI 用量监控

## 证据(README 行号)

> L230: Usagebar is a local status-bar client. It discovers credentials already stored by provider tools, requests usage d
> L207: |Local credential discovery|Reuse the Claude Code, Codex, Cursor, Kimi Code, z.ai, and DeepSeek sign-ins already o
> L208: |Privacy-first operation|No Usagebar account, telemetry, analytics, or intermediary backend.|

## 星数曲线

```mermaid
xychart-beta
    title "betoxf/Usagebar 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 15 --> 26
    line [16, 19, 21, 22, 23, 24, 25, 25]
```

2026-12-04 16 → 2027-01-02 25（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `485cb44a8a40` · [字段定义](../../DATASET.md)*
