# jackwener/OpenCLI

⭐ 33,627 · JavaScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/jackwener/OpenCLI) · [官网](https://opencli.info/) · 个人维护 · 中文 README

**给 AI agent 把网站变成 CLI 的浏览器自动化工具**

通用浏览器自动化 CLI，将登录态的 Chrome 会话转化为人和 AI agent 可用的确定性接口。提供 170+ 内置站点适配器（Bilibili、知乎、Reddit 等）与 opencli browser 通用原语（导航、点击、填表、抽取、截图）。通过向 Claude Code、Cursor 等 agent 安装 skill 使其代为操作任意网站；命令默认 JSON 输出，适配器可自行编写并测试。npm 全局安装或 OpenCLIApp 桌面应用，需 Node.js ≥ 20.18.1 与 Chrome Bridge 扩展。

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

- 170+ 内置站点适配器，命令默认 JSON 输出并带结构化错误码
- 通过 opencli-browser 等 skill 接入 Claude Code、Cursor 等 agent
- 基于登录态 Chrome 操作，声明零 cookie 导出与零内置 LLM token 开销
- 提供 adapter init/check/test 流程编写与修复适配器

## 适用场景

- 让 Claude Code 用我的登录态操作小红书、B 站等网站抓数据
- 给任意网站写一个可复用的 CLI 命令适配器
- 在 CI/服务器中用命令行而非浏览器会话抓取页面

## 场景标签

`浏览器自动化` `编码 Agent` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L22: OpenCLI is a **general-purpose browser automation CLI for AI agents** and an **agent-browser alternative** (Apache-
> L27: - **Let AI Agents operate any website** — install the `opencli-browser` skill in your AI agent (Claude Code, Cursor
> L158: OpenCLI's browser commands are designed to be used by AI Agents — not run manually. Install skills into your AI ag

## 星数曲线

```mermaid
xychart-beta
    title "jackwener/OpenCLI 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 30956 --> 33869
    line [31198, 31216, 31225, 31244, 31281, 31309, 31342, 31356, 31391, 31516, 31553, 31574, 31605, 31766, 31891, 32303, 33051, 33106, 33197, 33253, 33359, 33477, 33518, 33582, 33609, 33627]
```

2026-11-21 31,198 → 2026-12-20 33,627（+2,429）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4a2ec3592473` · [字段定义](../../DATASET.md)*
