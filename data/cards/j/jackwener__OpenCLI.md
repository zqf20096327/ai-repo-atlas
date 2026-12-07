# jackwener/OpenCLI

⭐ 31,891 · JavaScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/jackwener/OpenCLI) · [官网](https://opencli.info/) · 个人维护 · 中文 README

**把任意网站变成 CLI，供 AI agent 通过已登录 Chrome 操作网页**

通用浏览器自动化 CLI：无需站点适配器即可导航、点击、填表、提取与截图，内置 Bilibili、知乎、小红书、Reddit 等站点适配器提供可复用的确定性命令。命令默认输出 JSON 结构化结果，通过浏览器 Bridge 扩展连接本地 Chrome。面向 AI agent 设计：可将 opencli-browser 等 skill 安装进 Claude Code、Cursor 等代理，由代理用自然语言驱动页面操作；也提供适配器编写与自动修复流程。桌面端提供 OpenCLIApp，CLI 场景走 npm 安装，npm 安装需 Node.js >= 20.18.1。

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

- 内置多站点适配器，命令默认输出 JSON 并带统一错误结构
- opencli-browser skill 让 AI agent 用已登录 Chrome 导航、点击、填表、提取
- opencli-adapter-author skill 引导从站点侦察到适配器测试的端到端编写
- 支持多 Chrome profile 别名管理与一次性标签页清理策略

## 适用场景

- 让 Claude Code/Cursor 直接操作我登录过的浏览器完成填表和抓取
- 用命令行获取 Bilibili、HackerNews 等站点的热榜数据
- 为新网站编写可复用的 CLI 适配器并自动修复失效命令

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: OpenCLI is a **general-purpose browser automation CLI for AI agents** and an **agent-browser alternative**. Navigat
> L149: OpenCLI's browser commands are designed to be used by AI Agents — not run manually. Install skills into your AI ag
> L18: - **Let AI Agents operate any website** — install the `opencli-browser` skill in your AI agent (Claude Code, Cursor

## 星数曲线

```mermaid
xychart-beta
    title "jackwener/OpenCLI 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 30482 --> 32019
    line [30610, 30963, 31008, 31023, 31042, 31067, 31078, 31094, 31120, 31145, 31165, 31186, 31198, 31216, 31225, 31244, 31281, 31309, 31342, 31356, 31391, 31516, 31553, 31574, 31605, 31766, 31891]
```

2026-11-07 30,610 → 2026-12-07 31,891（+1,281）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e3cce5bfce68` · [字段定义](../../DATASET.md)*
