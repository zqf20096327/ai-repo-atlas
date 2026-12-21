# jackwener/OpenCLI

⭐ 33,652 · JavaScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/jackwener/OpenCLI) · [官网](https://opencli.info/) · 个人维护 · 中文 README

**把任意网站变成 CLI，供人与 AI 代理自动化已登录的 Chrome**

通用浏览器自动化 CLI（Apache-2.0），内置 170+ 站点适配器（Bilibili、知乎、Reddit、HackerNews 等），并提供通用浏览器原语（导航、点击、填表、抽取、截图）。命令默认输出 JSON，供 AI 代理（Claude Code、Cursor）通过安装技能调用，复用用户已登录的 Chrome 会话，无需导出 cookie。桌面端提供 OpenCLIApp（macOS/Windows 安装包），CLI 场景通过 npm 全局安装，要求 Node.js ≥ 20.18.1，并需安装 Browser Bridge 浏览器扩展。另提供适配器编写与修复技能。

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

- 170+ 内置站点适配器，命令默认输出 JSON 并带统一错误结构
- opencli-browser 技能让 AI 代理通过已登录 Chrome 操作任意页面
- opencli-adapter-author / opencli-autofix 技能支持编写与修复适配器
- 提供桌面应用 OpenCLIApp（系统托盘、诊断、更新、会话保活）

## 适用场景

- 让 Claude Code/Cursor 代理代替我操作已登录的网站页面
- 用命令行抓取 Bilibili/知乎/HackerNews 等站点内容
- 为未覆盖的网站编写并测试自己的适配器
- 在 CI/服务器上以 CLI 方式批量访问网页数据

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L30: OpenCLI is a **general-purpose browser automation CLI for AI agents** and an **agent-browser alternative** (Apache-
> L166: OpenCLI's browser commands are designed to be used by AI Agents — not run manually. Install skills into your AI ag
> L35: - **Let AI Agents operate any website** — install the `opencli-browser` skill in your AI agent (Claude Code, Cursor

## 星数曲线

```mermaid
xychart-beta
    title "jackwener/OpenCLI 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 30973 --> 33895
    line [31216, 31225, 31244, 31281, 31309, 31342, 31356, 31391, 31516, 31553, 31574, 31605, 31766, 31891, 32303, 33051, 33106, 33197, 33253, 33359, 33477, 33518, 33582, 33609, 33627, 33652]
```

2026-11-22 31,216 → 2026-12-21 33,652（+2,436）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e17c3be5a0ab` · [字段定义](../../DATASET.md)*
