# jackwener/Kaze

⭐ 447 · JavaScript · 推送 2026-12-29 · [GitHub](https://github.com/jackwener/Kaze) · [官网](https://kaze.build) · 个人维护 · 中文 README

**macOS/Windows 浏览器，内置可在标签页中代用户操作的 agent**

一款内置 agent 的日常浏览器：用户用一句话下达任务，agent 在独立的后台标签页中执行，展示每一步、允许随时接管，并在支付、发送、删除前请求确认。复用浏览器中已有的登录态，支持发帖、导出账单、比价、定时任务等操作；完成过的操作可保存为 skill，并带有 skills market。模型可接 ChatGPT 登录、自有 API key 或任意 OpenAI-compatible endpoint。通过 MCP server 把浏览器工具开放给 Claude Code、Codex 等外部 agent。提供 macOS dmg 与 Windows exe 安装包，免费、无需账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 在专属后台标签页工作，操作前以卡片形式请求用户确认
- 复用浏览器已有登录态，支持发帖、账单导出、比价、定时任务
- 完成的操作可保存为站点 skill，并提供 skills market 一键添加
- 通过 MCP server 连接 Claude Code、Codex、Cursor 等外部 agent

## 适用场景

- 让 agent 用我已登录的账号代我发帖、整理数据
- 把浏览过的页面、比价、导出账单这类事用一句话交给 agent
- 让 Claude Code 等外部 agent 读取和操作我浏览器里已登录的页面

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Kaze is a browser you use every day that has an agent built in. Ask it for something and it
> L22: browser often doesn't make a good everyday browser. Kaze is built to be both: a real browser for
> L117: |**Its own tabs, never yours**|The agent works in background tabs gathered in a group named for the task. Your tab

## 星数曲线

```mermaid
xychart-beta
    title "jackwener/Kaze 星数(近 17 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 308 --> 459
    line [320, 327, 326, 328, 329, 334, 339, 340, 392, 401, 404, 433, 436, 441, 442, 446, 447]
```

2026-12-10 320 → 2026-12-31 447（+127）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `0eabd43a0982` · [字段定义](../../DATASET.md)*
