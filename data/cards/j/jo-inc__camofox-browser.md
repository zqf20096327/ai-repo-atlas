# jo-inc/camofox-browser

⭐ 12,917 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/jo-inc/camofox-browser) · [官网](https://github.com/jo-inc/camofox-browser#readme) · 组织维护

**为 AI agent 提供反检测无头浏览器的 REST/MCP 服务**

基于 Camoucat（原 Camoufox，C++ 层指纹伪造的 Firefox 分支）封装的反检测浏览器服务，通过 REST API 与 MCP/OpenClaw 工具（31 个）供 AI agent 调用：提供可访问性快照、稳定元素引用、搜索宏、Cookie 导入、代理+GeoIP、文件上传、下载捕获、结构化抽取、会话隔离与 VNC 交互登录。空闲时内存约 40MB，支持 Docker/Fly.io/Railway 部署。YouTube 转录依赖可选的 yt-dlp；首次启动需下载约 1.3GB 的浏览器二进制。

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

- C++ 层指纹伪造（WebGL、AudioContext、WebRTC 等），绕过 Cloudflare 与多数 bot 检测
- HTTP API 与 MCP/OpenClaw 工具共享同一契约，31 个浏览器操作工具
- 可访问性快照较原始 HTML 缩小约 90%，含稳定元素引用
- 支持 Docker、Fly.io、Railway 部署及 noVNC 交互登录导出会话状态

## 适用场景

- 让 AI agent 浏览被 bot 检测拦截的站点
- 为 agent 提供低 token 消耗的网页快照与交互接口
- 导入浏览器 Cookie 让 agent 以已登录状态访问站点
- 在小内存 VPS 或树莓派上与既有服务共用部署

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
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12555 --> 12944
    line [12587, 12597, 12611, 12614, 12625, 12635, 12666, 12680, 12692, 12699, 12704, 12711, 12725, 12741, 12751, 12768, 12781, 12796, 12804, 12808, 12819, 12836, 12842, 12858, 12901, 12912, 12912]
```

2026-12-03 12,587 → 2027-01-02 12,912（+325）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `6205d73715cc` · [字段定义](../../DATASET.md)*
