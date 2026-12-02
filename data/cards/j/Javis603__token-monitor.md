# Javis603/token-monitor

⭐ 4,029 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Javis603/token-monitor) · [官网](http://javis-ai.com/token-monitor/) · 个人维护

**桌面小组件：追踪 56+ AI 编码工具的 token 用量与额度**

本地优先的桌面应用，读取 Claude Code、Codex、Cursor 等 56+ AI 编码工具的本地日志与数据库，汇总显示 token 用量、成本、额度限制与会话明细，支持按工具、设备、模型、会话、项目拆分。单机使用无需服务器；多设备通过自托管 hub（SSE 推送）、iCloud 或 Cloudflare Worker 同步。提供 macOS 刘海面板、菜单栏、屏幕边缘停靠、悬浮气泡与原生小组件等展示形态，支持 CSV/JSON 导出与插件扩展。macOS 13+、Windows 10+、Linux x64 可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取各工具本地日志/数据库统计 token 用量、成本与额度窗口（会话/日/周/计费/余额）
- 多设备实时同步：自托管 hub（Node CLI/Cloudflare Worker）或 iCloud Drive
- 多种桌面形态：刘海面板、菜单栏/托盘、Edge Dock、悬浮气泡、原生 macOS 小组件
- Headless agent 可从服务器、SSH 主机与 WSL 上报用量

## 适用场景

- 多台机器同时使用 AI 编码工具时集中查看各账号用量与额度
- 按项目/模型统计 AI 成本并导出 CSV 供 Grafana 或表格分析
- 在菜单栏或刘海实时查看当前会话 token 消耗与额度重置时间

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L20: A desktop app that shows live token usage and AI Tool Limits across 56+ AI coding tools — Claude Code, Codex, Curso
> L113: Most usage monitors are useful on the machine they run on. Token Monitor is built for multi-device work: each devi
> L159: - **Self-hosted sync backend** — in-widget hub, Node CLI hub, or Cloudflare Worker

## 星数曲线

```mermaid
xychart-beta
    title "Javis603/token-monitor 星数(近 26 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 3253 --> 4099
    line [3450, 3468, 3482, 3497, 3323, 3592, 3626, 3645, 3668, 3682, 3695, 3701, 3712, 3724, 3741, 3751, 3763, 3784, 3808, 3832, 3879, 3922, 3941, 3963, 3988, 4029]
```

2026-10-30 3,450 → 2026-12-02 4,029（+579）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `e64e10984bf5` · [字段定义](../../DATASET.md)*
