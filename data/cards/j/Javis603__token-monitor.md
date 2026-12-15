# Javis603/token-monitor

⭐ 4,338 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Javis603/token-monitor) · [官网](http://javis-ai.com/token-monitor/) · 个人维护

**监测 56+ AI 编程工具 token 用量与额度的本地桌面应用**

本地优先的桌面监控应用：读取各 AI 编程工具在本机的日志/数据库，汇总 token 用量、费用、订阅与限额窗口，支持按工具、设备、模型、会话、项目维度分解；通过 SSE hub 或 iCloud 在多设备间同步，可自托管 Node CLI/Cloudflare Worker 后端，另有 headless agent 报告服务器与 WSL 用量。提示词、响应与源码不上传。macOS 提供官方 Homebrew Cask，Windows/Linux 从 GitHub Releases 下载。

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

- 读取本地日志实时追踪 56+ AI 编程工具的 token 用量，无需服务器
- 多设备同步：SSE hub、iCloud、Node CLI hub 或 Cloudflare Worker 自托管
- 限额检测覆盖 34+ provider 的会话/日/周/计费窗口，支持多账号与 Codex 一键切换
- 多形态展示：刘海面板、屏幕边缘停靠、菜单栏、浮动气泡、macOS 原生小组件

## 适用场景

- 同时使用多个 AI 编程工具时统一查看各设备的 token 消耗与费用
- 跟踪多个账号的限额窗口，避免撞配额
- 本地归档用量数据，导出 CSV/JSON 做分析与报表

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L20: A desktop app that shows live token usage and AI Tool Limits across 56+ AI coding tools — Claude Code, Codex, Curso
> L121: Most usage monitors are useful on the machine they run on. Token Monitor is built for multi-device work: each devi
> L167: - **Self-hosted sync backend** — in-widget hub, Node CLI hub, or Cloudflare Worker

## 星数曲线

```mermaid
xychart-beta
    title "Javis603/token-monitor 星数(近 25 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 3650 --> 4400
    line [3712, 3724, 3741, 3751, 3763, 3784, 3808, 3832, 3879, 3922, 3941, 3963, 3988, 4029, 4061, 4088, 4106, 4131, 4149, 4180, 4244, 4272, 4287, 4315, 4338]
```

2026-11-16 3,712 → 2026-12-15 4,338（+626）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `390ce4f027c9` · [字段定义](../../DATASET.md)*
