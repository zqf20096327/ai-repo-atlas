# Javis603/token-monitor

⭐ 5,178 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Javis603/token-monitor) · [官网](http://javis-ai.com/token-monitor/) · 个人维护 · 中文 README

**给多设备开发者的 AI 编码工具 token 用量与额度监控桌面应用**

本地优先的桌面应用：读取本机上各 AI 编码工具的日志与数据库，汇总展示 token 用量、费用、额度窗口、会话明细，并按工具、设备、模型、项目拆分；多设备通过自建 hub（SSE 推送）、iCloud 或 Cloudflare Worker 同步。提供菜单栏/刘海/屏幕边缘/浮动气泡/widget 多种展示面、CLI、CSV/JSON 导出与 headless agent。支持 macOS/Windows/Linux，隐私声明称提示词与源码不上传。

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

- 覆盖 60+ AI 编码工具的用量读取与额度检测（会话/日/周/计费窗口）
- 实时多设备同步：in-widget hub、Node CLI hub 或 Cloudflare Worker
- 多展示面：刘海面板、Edge Dock、菜单栏、浮动气泡、macOS 原生 widget
- 本地归档已删除会话的用量，支持 CSV/JSON 导出

## 适用场景

- 在多台机器上统一查看各 AI 编码工具的 token 消耗与费用
- 监控 Claude Code、Codex 等账户的额度窗口与重置时间
- 把服务器/SSH/WSL 上的用量汇总到桌面仪表盘
- 导出用量数据供表格或 Grafana 分析

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L22: A desktop app that shows live token usage and AI Tool Limits across 60+ AI coding tools — Claude Code, Codex, Curso
> L26: Token usage, AI Tool Limits and session details from the AI coding tools and providers you already use:
> L132: Most usage monitors are useful on the machine they run on. Token Monitor is built for multi-device work: each devi

## 星数曲线

```mermaid
xychart-beta
    title "Javis603/token-monitor 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3915 --> 5292
    line [4029, 4061, 4088, 4106, 4131, 4149, 4180, 4244, 4272, 4287, 4315, 4338, 4375, 4408, 4543, 4676, 4750, 4792, 4850, 4891, 4912, 4938, 4963, 4996, 5030, 5143, 5178]
```

2026-12-02 4,029 → 2026-12-31 5,178（+1,149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ec5a91c58ab1` · [字段定义](../../DATASET.md)*
