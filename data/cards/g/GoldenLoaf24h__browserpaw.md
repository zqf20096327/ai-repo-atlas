# GoldenLoaf24h/browserpaw

⭐ 43 · TypeScript · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/GoldenLoaf24h/browserpaw) · [官网](https://chromewebstore.google.com/detail/browserpaw/kdghgnagnmhiajodpddfjelnfcdmdkac) · 个人维护 · 中文 README

**让 AI Agent 通过 CLI 控制日常 Chrome 浏览器的工具**

BrowserPaw 为具备 shell 能力的 AI Agent 提供对桌面 Chrome/Chromium 配置文件的命令行控制：复用用户已登录的会话、Cookie 与扩展，无需另起 headless 浏览器。Agent 读取其 Agent Skill，经本地回环桥接（Native Messaging）执行 `browserpaw` CLI 命令，返回 JSON/文本回执或截图、trace 等本地文件路径。支持历史、书签、下载、Cookie、网络捕获、CDP 等操作，v5 用统一 CLI 与 Agent Skill 替代了 v4 的 MCP server。提供 npm CLI 与四个官方客户端插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 复用日常浏览器配置文件的登录态、Cookie 与扩展
- 统一 `browserpaw` CLI 经本地回环桥接执行，返回紧凑回执避免膨胀 Agent 上下文
- 自学习站点技能与 CLI recipe 保存于 `~/.browserpaw`，支持 patch/validate/激活流程
- 提供 DeepSeek Harness、Hermes、Claude Code、ChatGPT/Codex 四个客户端插件

## 适用场景

- 让 Codex/Claude Code 等 Agent 操作已登录的浏览器完成网页任务
- 通过 Agent 查询/导出浏览器历史、书签、下载与 Cookie
- 捕获页面网络请求与控制台用于调试

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: BrowserPaw gives any shell-capable AI Agent fast, deterministic command-line control of your everyday desktop Chrome
> L7: The Agent reads the BrowserPaw Agent Skill, runs compact `browserpaw` CLI commands over an authenticated local loopb

## 星数曲线

```mermaid
xychart-beta
    title "GoldenLoaf24h/browserpaw 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-25", "2026-12-06"]
    y-axis "stars" 36 --> 44
    line [37, 41, 43, 43]
```

2026-11-06 37 → 2026-12-06 43（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `71db8b3d6806` · [字段定义](../../DATASET.md)*
