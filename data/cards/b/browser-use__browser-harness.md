# browser-use/browser-harness

⭐ 19,583 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/browser-use/browser-harness) · [官网](https://browser-harness.com) · 组织维护

**让 Claude Code/Codex/Cursor 驱动你已登录的真实 Chrome**

Browser Harness 通过 Chrome DevTools Protocol（CDP）让编码代理（Claude Code、Codex、Cursor 等）控制用户本机已登录的 Chrome，执行打开页面、点击、输入、读取与下载等操作。安装方式为把一段设置提示词粘贴给编码代理，由其执行 `uv tool install browser-use` 并完成远程调试连接；代理在工作中会把缺失的辅助函数写入本地工作区，使能力随任务累积。现已成为 Browser Use 的内部引擎，提供 `browser-use` CLI、MCP 服务器与技能注册命令，旧的 `browser-harness` 命令继续可用。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 3.3 天,年发版 14,86 位贡献者
- 涨星:近 1 天 **+15**(自 20261016 起算)
- 安装:github 包 `release-assets` 月下载无数据
- 平台:— · 协议:MCP

## 能力要点

- 通过 CDP 驱动用户真实已登录的 Chrome（Chrome 144+ 需在 chrome://inspect 勾选远程调试并点击 Allow）
- 代理可在本地工作区自行编写可复用 helper，源码目录保持受保护
- 提供 MCP 服务器（browser-use --cli-mcp），任意 MCP 客户端可调用
- 附带与 Playwright MCP、Chrome DevTools MCP、agent-browser 的同条件评测数据

## 适用场景

- 让编码代理以我的登录状态完成网页操作（如下载自己账号的视频）
- 通过 MCP 客户端把浏览器控制接入现有代理工作流
- 需要操作已登录站点的浏览器自动化任务

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Part of Browser Use, stealth browser infrastructure for AI agents.** 90.5% through bot walls on Stealth Bench V2, 
> L6: > **Browser Harness is now the engine inside Browser Use.** Use the `browser-use` CLI: same helpers and daemon, plus
> L20: Browser Harness lets Claude Code, Codex or Cursor use your real Chrome browser: open pages, click, type, read and d

## 星数曲线

```mermaid
xychart-beta
    title "browser-use/browser-harness 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 19230 --> 19615
    line [19262, 19275, 19278, 19301, 19312, 19341, 19364, 19383, 19390, 19398, 19413, 19432, 19447, 19457, 19467, 19475, 19493, 19507, 19521, 19530, 19536, 19546, 19557, 19568, 19570, 19575, 19583]
```

2026-11-27 19,262 → 2026-12-26 19,583（+321）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `4f9e7b32c866` · [字段定义](../../DATASET.md)*
