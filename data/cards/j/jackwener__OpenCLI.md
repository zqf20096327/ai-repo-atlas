# jackwener/OpenCLI

⭐ 34,020 · JavaScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/jackwener/OpenCLI) · [官网](https://opencli.build/) · 个人维护 · 中文 README

**把已登录网站变成 CLI 命令供人与 AI agent 自动化操作**

通用浏览器自动化 CLI：通过 Browser Bridge 扩展连接本地登录态的 Chrome/Chromium，无需导出 cookie；提供 170+ 内置站点适配器（Bilibili、知乎、小红书、Reddit 等）与一组 `opencli browser` 通用页面原语（navigate/click/fill/extract/screenshot 等）。命令默认输出 JSON 并带统一错误结构与退出码。面向人类提供直接命令行用法，面向 AI agent（Claude Code、Cursor、Codex）提供可安装的 skill 包与插件市场，agent 以自然语言驱动页面操作；另提供适配器编写/自修复 skill 与桌面应用 OpenCLIApp。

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

- 170+ 内置站点适配器，命令默认返回结构化 JSON
- 通过 Browser Bridge 扩展复用已登录 Chrome 会话
- 面向 agent 的 4 个 skill：browser / adapter-author / autofix / usage
- 结构化 DOM 快照读取页面内容而非截图

## 适用场景

- 让 Claude Code/Cursor 通过我的登录态操作网页完成抓表、下单类流程
- 用命令行直接调用 Bilibili/HackerNews 等站点的数据命令
- 为新站点编写可复用的适配器并测试

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L36: OpenCLI is a **general-purpose browser automation CLI for AI agents** and an **agent-browser alternative** (Apache-
> L41: - **Let AI Agents operate any website** — install the `opencli-browser` skill in your AI agent (Claude Code, Cursor
> L172: OpenCLI's browser commands are designed to be used by AI Agents — not run manually. Install skills into your AI ag

## 星数曲线

```mermaid
xychart-beta
    title "jackwener/OpenCLI 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 31309 --> 34243
    line [31553, 31574, 31605, 31766, 31891, 32303, 33051, 33106, 33197, 33253, 33359, 33477, 33518, 33582, 33609, 33627, 33652, 33697, 33726, 33747, 33785, 33810, 33836, 33863, 33977, 33999, 33999]
```

2026-12-03 31,553 → 2027-01-02 33,999（+2,446）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b4776bfe0b03` · [字段定义](../../DATASET.md)*
