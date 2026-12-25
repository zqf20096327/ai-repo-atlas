# betoxf/Usagebar

⭐ 24 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/betoxf/Usagebar) · [官网](https://bullfighterstudio.com/usagebar) · 个人维护

**macOS 菜单栏应用：集中显示 AI 编码工具的用量额度与重置时间**

原生 Swift 菜单栏应用，追踪 Claude Code、Codex、Cursor、Kimi Code、z.ai、Qwen 的用量限制（5 小时窗口、每周上限）及 DeepSeek 余额，并显示各自重置时间。机制：自动发现本机已存的各工具 CLI 凭据，直接向服务商 API 请求用量并渲染，无中间服务器、无账号、无遥测；默认每 2 分钟刷新当前显示的服务商。要求 macOS 14+ 与受支持的服务商账号；当前 release 未经公证，也可下载 zip 或从源码构建。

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

- 一个状态项追踪 Claude、Codex、Kimi Code、Cursor、z.ai、Qwen 用量与 DeepSeek 余额
- 本地凭据自动发现：复用已装的 Claude Code/Codex/Cursor/Kimi Code 等登录，无需粘贴 API key
- 隐私优先：无账号、无遥测、无中间后端，用量直连服务商
- 提供面向 AI agent 的安装指引（Claude Code/Codex/Cursor/Gemini CLI 等命令）

## 适用场景

- 编码时不打开浏览器即可查看 5 小时窗口与每周额度剩余
- 同时使用多个 AI 编码订阅，想在菜单栏轮换显示各家用量
- 查看 DeepSeek 预付余额与各服务商额度重置时间

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L3:  Claude Code, Codex, Cursor, Kimi Code, z.ai, and Qwen usage limits, plus your DeepSeek balance, directly in your ma
> L207: |Local credential discovery|Reuse the Claude Code, Codex, Cursor, Kimi Code, z.ai, and DeepSeek sign-ins already o
> L230: Usagebar is a local status-bar client. It discovers credentials already stored by provider tools, requests usage d

## 星数曲线

```mermaid
xychart-beta
    title "betoxf/Usagebar 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-24", "2026-12-25"]
    y-axis "stars" 15 --> 25
    line [16, 19, 21, 22, 23, 24, 24]
```

2026-11-26 16 → 2026-12-25 24（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0c98e3db4ee3` · [字段定义](../../DATASET.md)*
