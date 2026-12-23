# jackwener/OpenCLI

⭐ 33,726 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/jackwener/OpenCLI) · [官网](https://opencli.info/) · 个人维护 · 中文 README

**把登录态网站变成 CLI 与浏览器原语，供 AI agent 驱动**

通用浏览器自动化 CLI：将已登录 Chrome 中的网站操作封装为确定性命令行接口，内置 170+ 站点适配器（Bilibili、知乎、小红书、Reddit 等），并提供 opencli browser 通用原语（导航、点击、填表、提取、截图、网络拦截）。通过 Browser Bridge 扩展与本地守护进程连接 Chrome/Chromium，命令默认返回 JSON。面向 AI agent 提供可安装的技能包（适配器编写、自动修复、浏览器驱动、用法参考），支持 Claude Code、Cursor、Codex 等 agent 平台的插件市场安装，输出不消耗内置 LLM token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 100,252 位贡献者
- 涨星:近 1 天 **+46**(自 20261016 起算)
- 安装:npm 包 `@jackwener/opencli` 月下载 87,363
- 平台:WINDOWS / MACOS · 协议:—

## 能力要点

- 170+ 内置站点适配器，命令默认 JSON 输出
- 通过登录态 Chrome 驱动网页操作，结构化 DOM 快照读取页面
- 提供 opencli-browser 等 4 个 agent 技能及 Codex 插件市场安装
- opencli-adapter-author 技能端到端指导编写新站点适配器

## 适用场景

- 让 Claude Code/Cursor 等 agent 用我已登录的账号操作任意网站
- 用命令行批量抓取知乎热榜、B 站热门等站点数据
- 为没有 API 的网站编写可复用的适配器命令

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L34: OpenCLI is a **general-purpose browser automation CLI for AI agents** and an **agent-browser alternative** (Apache-
> L39: - **Let AI Agents operate any website** — install the `opencli-browser` skill in your AI agent (Claude Code, Cursor
> L170: OpenCLI's browser commands are designed to be used by AI Agents — not run manually. Install skills into your AI ag

## 星数曲线

```mermaid
xychart-beta
    title "jackwener/OpenCLI 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 30975 --> 33976
    line [31225, 31244, 31281, 31309, 31342, 31356, 31391, 31516, 31553, 31574, 31605, 31766, 31891, 32303, 33051, 33106, 33197, 33253, 33359, 33477, 33518, 33582, 33609, 33627, 33652, 33697, 33726]
```

2026-11-24 31,225 → 2026-12-23 33,726（+2,501）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6d1e30d6932f` · [字段定义](../../DATASET.md)*
