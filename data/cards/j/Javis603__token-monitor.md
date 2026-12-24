# Javis603/token-monitor

⭐ 4,938 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Javis603/token-monitor) · [官网](http://javis-ai.com/token-monitor/) · 个人维护 · 中文 README

**跨设备同步的桌面应用：统一监控 59+ AI 编码工具的 token 用量与额度**

本地优先的桌面应用，读取各 AI 编码工具在本机的日志与转录文件，汇总显示 token 用量、费用、账号额度与 session 详情，覆盖 Claude Code、Codex、Cursor、GitHub Copilot 等 59+ 工具，并按工具/设备/模型/项目维度拆分。多设备通过自托管 hub（Node CLI、Cloudflare Worker 或 iCloud）以 SSE 实时同步；单机使用无需服务器。提供 macOS 刘海面板、菜单栏、Edge Dock、浮动气泡、原生小组件等界面形态，另有 CLI、无头 agent 与实验性插件系统。支持 CSV/JSON 导出，隐私声明为提示词与源码不出本机。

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

- 读取本地日志跟踪 59+ AI 编码工具的 token 用量与费用
- 多设备实时同步，支持自托管 hub（Node CLI / Cloudflare Worker / iCloud）
- provider 额度窗口检测与多账号管理，含一键 Codex 账号切换
- 刘海面板、菜单栏、Edge Dock、浮动气泡、macOS 原生小组件多种展示形态

## 适用场景

- 在多台机器上统一查看各 AI 编码工具的用量与订阅额度
- 跟踪多个账号/订阅的费用与重置周期
- 导出用量数据到 Grafana 或表格做进一步分析

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L21: A desktop app that shows live token usage and AI Tool Limits across 59+ AI coding tools — Claude Code, Codex, Curso
> L130: Most usage monitors are useful on the machine they run on. Token Monitor is built for multi-device work: each devi
> L175: - **Local-first** — no servers needed for single-device use

## 星数曲线

```mermaid
xychart-beta
    title "Javis603/token-monitor 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3724 --> 5020
    line [3832, 3879, 3922, 3941, 3963, 3988, 4029, 4061, 4088, 4106, 4131, 4149, 4180, 4244, 4272, 4287, 4315, 4338, 4375, 4408, 4543, 4676, 4750, 4792, 4850, 4891, 4912]
```

2026-11-25 3,832 → 2026-12-24 4,912（+1,080）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `3249d2db83cf` · [字段定义](../../DATASET.md)*
