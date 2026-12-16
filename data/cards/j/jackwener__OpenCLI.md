# jackwener/OpenCLI

⭐ 33,477 · JavaScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/jackwener/OpenCLI) · [官网](https://opencli.info/) · 个人维护 · 中文 README

**把网站转成 CLI 的浏览器自动化工具，供 AI agent 调用**

OpenCLI 是一个面向 AI agent 的通用浏览器自动化 CLI，将登录态下的 Chrome 会话转成确定性命令接口：内置 170+ 站点适配器（Bilibili、知乎、Reddit 等），并提供 navigate/click/fill/extract/screenshot 等通用浏览器原语命令，默认输出 JSON，不导出 cookie、不内置 LLM token 开销。通过 Chrome 扩展加本地 daemon 连接浏览器；以 npm 包或桌面应用 OpenCLIApp 分发；支持向 Claude Code、Cursor 等 agent 安装 opencli-browser 等 skills，由 agent 以自然语言驱动网页操作；提供适配器编写、校验、测试的完整流程。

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

- 170+ 内置站点适配器，命令默认返回 JSON 结构
- 通过 Browser Bridge 扩展操作登录态 Chrome，零 cookie 导出
- 提供 opencli-browser / adapter-author / autofix 等可安装的 agent skills
- 适配器编写全流程：init → check → test

## 适用场景

- 让 Claude Code 或 Cursor 用我的登录浏览器自动操作网站
- 在命令行直接抓取 Bilibili、HackerNews 等站点数据
- 为新网站编写可复用的 CLI 适配器

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L18: OpenCLI is a **general-purpose browser automation CLI for AI agents** and an **agent-browser alternative** (Apache-
> L23: - **Let AI Agents operate any website** — install the `opencli-browser` skill in your AI agent (Claude Code, Cursor
> L154: OpenCLI's browser commands are designed to be used by AI Agents — not run manually. Install skills into your AI ag

## 星数曲线

```mermaid
xychart-beta
    title "jackwener/OpenCLI 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 30885 --> 33712
    line [31120, 31145, 31165, 31186, 31198, 31216, 31225, 31244, 31281, 31309, 31342, 31356, 31391, 31516, 31553, 31574, 31605, 31766, 31891, 32303, 33051, 33106, 33197, 33253, 33359, 33477]
```

2026-11-17 31,120 → 2026-12-16 33,477（+2,357）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `04e92a175047` · [字段定义](../../DATASET.md)*
