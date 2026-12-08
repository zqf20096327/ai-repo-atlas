# jackwener/OpenCLI

⭐ 32,303 · JavaScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/jackwener/OpenCLI) · [官网](https://opencli.info/) · 个人维护 · 中文 README

**把任意网站变成 CLI，让 AI agent 操作登录态浏览器**

通用浏览器自动化 CLI：将网站与浏览器会话转为确定性接口，供人类与 AI agent 使用。三条使用路径：内置适配器（Bilibili、Zhihu、Reddit 等）提供固定站点命令；把 opencli-browser 等 skill 安装进 Claude Code/Cursor 等 agent，agent 借助登录态 Chrome 完成导航、点击、填表、提取；用 opencli-adapter-author skill 端到端编写新适配器。命令默认输出 JSON，桌面版提供安装包与系统托盘 UI，npm 方式需 Node.js >= 20.18.1 并配合 Chrome Bridge 扩展与本地守护进程。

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

- 无需站点适配即可导航、点击、填表、提取、截图任意网页
- 通过 skill 接入 Claude Code/Cursor 等 agent，复用用户登录态 Chrome 会话
- 内置多站点适配器，并提供适配器编写、测试与自动修复（autofix）skill
- 命令默认 JSON 输出，多 Chrome profile 支持与显式会话管理

## 适用场景

- 让 AI agent 帮我检查小红书通知、填表单或抓取页面数据
- 为尚未覆盖的网站编写可复用的命令行适配器
- 在 CI/服务器环境用 CLI 确定性抓取站点数据
- 内置适配器失效时用 autofix skill 修复命令

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: OpenCLI is a **general-purpose browser automation CLI for AI agents** and an **agent-browser alternative**. Navigat
> L22: - **Let AI Agents operate any website** — install the `opencli-browser` skill in your AI agent (Claude Code, Cursor
> L153: OpenCLI's browser commands are designed to be used by AI Agents — not run manually. Install skills into your AI ag

## 星数曲线

```mermaid
xychart-beta
    title "jackwener/OpenCLI 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 30871 --> 31983
    line [30963, 31008, 31023, 31042, 31067, 31078, 31094, 31120, 31145, 31165, 31186, 31198, 31216, 31225, 31244, 31281, 31309, 31342, 31356, 31391, 31516, 31553, 31574, 31605, 31766, 31891, 31891]
```

2026-11-08 30,963 → 2026-12-08 31,891（+928）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `9ccf2f4c6f12` · [字段定义](../../DATASET.md)*
