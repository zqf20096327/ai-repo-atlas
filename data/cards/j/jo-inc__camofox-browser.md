# jo-inc/camofox-browser

⭐ 12,858 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/jo-inc/camofox-browser) · [官网](https://github.com/jo-inc/camofox-browser#readme) · 组织维护

**给 AI agent 提供反检测无头浏览的 REST API 服务器**

基于 Camoucat（原 Camoufox，C++ 层伪造指纹的 Firefox 分支）封装的无头浏览器服务器，通过 REST API 向 AI agent 暴露浏览器操作：无障碍树快照（较原始 HTML 缩小约 90%）、稳定元素引用、搜索宏、cookie 导入、会话隔离与持久化、VNC 交互登录、结构化抽取、Playwright trace 采集。支持 Docker、Fly.io、Railway 部署，亦提供 OpenClaw 插件与 31 个 MCP 工具，附带自动生成的 OpenAPI 文档。可选依赖 yt-dlp 用于 YouTube 字幕提取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C++ 层指纹伪造（WebGL、AudioContext、WebRTC 等），绕过 Cloudflare 等机器人检测
- 无障碍快照较原始 HTML 缩小约 90%，元素引用稳定
- HTTP API 与 31 个 MCP/OpenClaw 工具由单一契约保证一致性
- 支持 cookie 导入、会话持久化、VNC 登录与代理 GeoIP

## 适用场景

- 让 AI agent 访问有反爬检测的网站并稳定抓取内容
- 用 token 更省的无障碍快照驱动 agent 浏览器操作
- 导入已有浏览器 cookie 让 agent 以登录态访问站点
- 在树莓派或低配 VPS 上与既有服务共享部署浏览器服务

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Anti-detection browser server for AI agents, powered by Camoucat (formerly Camoufox)
> L36: This project wraps that engine in a REST API built for agents: accessibility snapshots instead of bloated HTML, sta
> L78: **Full HTTP ↔ agent-tool parity.** Every browser action Camofox exposes over HTTP is also a first-class MCP / OpenC

## 星数曲线

```mermaid
xychart-beta
    title "jo-inc/camofox-browser 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 12524 --> 12888
    line [12554, 12572, 12587, 12597, 12611, 12614, 12625, 12635, 12666, 12680, 12692, 12699, 12704, 12711, 12725, 12741, 12751, 12768, 12781, 12796, 12804, 12808, 12819, 12836, 12842, 12858, 12858]
```

2026-11-30 12,554 → 2026-12-29 12,858（+304）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `40816eed92d3` · [字段定义](../../DATASET.md)*
