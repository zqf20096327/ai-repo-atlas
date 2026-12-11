# jackwener/OpenCLI

⭐ 33,051 · JavaScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/jackwener/OpenCLI) · [官网](https://opencli.info/) · 个人维护 · 中文 README

**把网站变成 CLI 的浏览器自动化工具，供 AI agent 调用**

通用浏览器自动化 CLI：通过用户已登录的 Chrome 操作网站，提供 170+ 内置站点适配器与通用浏览器原语命令（导航、点击、填表、提取、截图、网络拦截）。命令默认输出 JSON，便于 AI agent（Claude Code、Cursor 等）通过安装的技能以自然语言驱动浏览器。以 npm 包分发，另提供桌面 App（OpenCLIApp）管理系统托盘、浏览器连接与登录保活；新适配器可由配套 skill 引导端到端编写与测试。使用需安装 Browser Bridge Chrome 扩展与本地 daemon。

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

- 170+ 内置站点适配器（Bilibili、Zhihu、Reddit、Twitter/X 等）
- 浏览器原语命令默认 JSON 输出，面向 AI agent 设计
- 4 个可安装技能：adapter 编写、autofix 修复、browser 驱动、usage 参考
- 通过已登录 Chrome 会话操作，无需导出 cookie

## 适用场景

- 让 AI agent 用我已登录的账号抓取或操作网站数据
- 用 CLI 命令替代人工浏览器操作获取站点信息
- 为未覆盖的网站编写并测试自己的适配器
- 修复失效的内置站点命令

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: OpenCLI is a **general-purpose browser automation CLI for AI agents** and an **agent-browser alternative** (Apache-
> L23: - **Let AI Agents operate any website** — install the `opencli-browser` skill in your AI agent (Claude Code, Cursor
> L154: OpenCLI's browser commands are designed to be used by AI Agents — not run manually. Install skills into your AI ag

## 星数曲线

```mermaid
xychart-beta
    title "jackwener/OpenCLI 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 30842 --> 33251
    line [31042, 31067, 31078, 31094, 31120, 31145, 31165, 31186, 31198, 31216, 31225, 31244, 31281, 31309, 31342, 31356, 31391, 31516, 31553, 31574, 31605, 31766, 31891, 32303, 33051, 33051]
```

2026-11-12 31,042 → 2026-12-11 33,051（+2,009）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a20d035d6a4f` · [字段定义](../../DATASET.md)*
