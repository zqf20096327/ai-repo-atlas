# oss-invisible/playwright_mcp

⭐ 609 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/oss-invisible/playwright_mcp) · [官网](https://github.com/feder-cr/invisible_playwright_mcp/wiki) · 个人维护

**抗反爬检测的 Playwright MCP 浏览器代理服务器**

以 MCP 服务器与独立 Web UI 两种形态提供浏览器自动化：接入 Claude Code、Codex、Gemini CLI 等助手由 AI 代理操作，或用 OpenRouter key 通过 Web UI 独立运行。基于 stealth Firefox 引擎模拟真人操作（指针移动、键盘输入），支持代理、固定浏览器身份的 seed、profile 持久化，并可被动录制网络流量（脱敏 cookie/授权头）。本地运行，无自有服务器，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对反爬机制不可见的 stealth Firefox 浏览器引擎
- 两种使用方式：MCP 接入 AI 助手 / 带 Web UI 独立运行
- seed 固定浏览器指纹，代理跟随时区/地区/出口
- browser_network 被动捕获流量，cookie 与授权头脱敏

## 适用场景

- 让 AI 助手代为查询机票等需真实网页操作的信息
- 被反爬拦截场景下的浏览器自动化与数据采集
- 用固定浏览器身份跑可复现的自动化任务
- 捕获并过滤浏览器网络请求的响应内容

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L1: invisible_playwright_mcp, a browser agent anti-bots cannot see. An animation: asked in Claude Code for the cheapest 
> L11: ### 1. From your assistant, over MCP
> L54: We bring the interface, you bring an OpenRouter key.

## 星数曲线

```mermaid
xychart-beta
    title "oss-invisible/playwright_mcp 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 578 --> 902
    line [872, 875, 819, 813, 801, 715, 688, 690, 691, 692, 693, 695, 697, 699, 648, 649, 615, 605, 607, 608, 609, 609]
```

2026-11-24 872 → 2026-12-23 609（-263）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `05454a312051` · [字段定义](../../DATASET.md)*
