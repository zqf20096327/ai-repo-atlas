# jo-inc/camofox-browser

⭐ 12,912 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/jo-inc/camofox-browser) · [官网](https://github.com/jo-inc/camofox-browser#readme) · 组织维护

**为 AI agent 提供反检测无头浏览器的 REST/MCP 服务**

基于 Camoucat（原 Camoufox，C++ 层伪造指纹的 Firefox 分支）封装的浏览器服务器，通过 REST API 供 AI agent 调用：提供可访问性快照（约比原始 HTML 小 90%）、稳定元素引用、搜索宏、Cookie 导入、代理与 GeoIP、会话隔离与持久化、VNC 交互登录、下载捕获等。同时以 MCP/OpenClaw 工具形式暴露同一套 31 个浏览器操作，HTTP 与工具由共享契约保证一致。可选依赖 yt-dlp 用于 YouTube 字幕提取。支持 Docker、Fly.io、Railway 部署。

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

- C++ 层指纹伪造，绕过 Cloudflare 及多数 bot 检测
- 31 个 MCP/OpenClaw 工具与 HTTP API 由共享契约保持对齐
- 可访问性快照节省 token，支持大页截断分页
- 空闲内存约 40MB，支持 Raspberry Pi/VPS 等低配环境

## 适用场景

- 让 AI agent 浏览被反爬机制拦截的真实网页
- 通过 Cookie 导入让 agent 以登录态抓取站点
- 在低配 VPS 或树莓派上与其他服务共用运行浏览器服务
- 用 VNC 可视化登录后导出存储状态供 agent 复用

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L36: This project wraps that engine in a REST API built for agents: accessibility snapshots instead of bloated HTML, sta
> L78: **Full HTTP ↔ agent-tool parity.** Every browser action Camofox exposes over HTTP is also a first-class MCP / OpenC

## 星数曲线

```mermaid
xychart-beta
    title "jo-inc/camofox-browser 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 12538 --> 12946
    line [12572, 12587, 12597, 12611, 12614, 12625, 12635, 12666, 12680, 12692, 12699, 12704, 12711, 12725, 12741, 12751, 12768, 12781, 12796, 12804, 12808, 12819, 12836, 12842, 12858, 12901, 12912]
```

2026-12-02 12,572 → 2027-01-01 12,912（+340）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `1ffc970c9d60` · [字段定义](../../DATASET.md)*
