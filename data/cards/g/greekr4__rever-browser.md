# greekr4/rever-browser

⭐ 96 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/greekr4/rever-browser) · [官网](https://github.com/greekr4/rever-browser/releases/latest) · 个人维护

**为编码 agent 探测网站 API 的桌面浏览器**

用 Rust 与 Servo 引擎构建的桌面浏览器，记录标签页发出的所有请求，并提供两类扫描：API Scan 驱动站点并绘制其可达的 API 地图（未拥有站点上改数据的请求只记录不发送），Red Team 对已授权主机做安全检查并输出报告。自带 agent 聊天运行 Claude Code 及任何支持 ACP 的 agent；外部 agent 通过随附的 revb CLI 驱动浏览器（开页、点击、读流量、重放请求），扫描结束时可将发现的端点导出为 CLI 或 OpenAPI 3.1。发布包仅限 macOS（Apple Silicon），Windows 需源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- API Scan 记录页面全部请求并生成 API 地图与 HTML 报告
- revb CLI 供外部编码 agent 驱动浏览器（ACP 协议）
- 扫描结果可导出为命令行工具或 OpenAPI 3.1 JSON，支持 diff/check
- 改写数据的请求在未验证拥有的站点上只记录不发送

## 适用场景

- 逆向分析网站前端背后调用的私有 API
- 给编码 agent 提供带登录态的浏览器执行环境
- 将抓到的请求导出成可复用的 API 客户端 CLI
- 对已授权站点做 API 安全检查并生成修复任务

## 场景标签

`浏览器自动化` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L25: Rever's own agent chat runs Claude Code, and Codex or any other agent that speaks ACP (Agent Client Protocol). Codi
> L18: Rever is a desktop browser that records every request its tabs make. It has two scans.
> L145: Releases are macOS only (Apple Silicon). On Windows, build it from source.

## 星数曲线

```mermaid
xychart-beta
    title "greekr4/rever-browser 星数(近 19 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 60 --> 99
    line [63, 65, 73, 74, 75, 76, 77, 78, 79, 81, 82, 84, 85, 86, 87, 88, 91, 96, 96]
```

2026-12-02 63 → 2026-12-31 96（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `db8eaea796d9` · [字段定义](../../DATASET.md)*
