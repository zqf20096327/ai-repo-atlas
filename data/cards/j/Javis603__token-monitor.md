# Javis603/token-monitor

⭐ 5,030 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Javis603/token-monitor) · [官网](http://javis-ai.com/token-monitor/) · 个人维护 · 中文 README

**跟踪 59+ AI 编程工具 token 用量、费用与限额的多设备桌面应用**

本地优先的桌面应用，读取本机上各 AI 编程工具的本地日志与会话文件，实时汇总 token 用量、费用、限额与 session 明细，并可通过 hub（自托管 Worker/Node CLI/iCloud）在多设备间近实时同步。数据呈现为主窗口、MacBook 刘海面板、菜单栏、屏幕边缘停靠条、悬浮气泡与 macOS 原生小组件等多种形态，支持按工具、模型、项目、设备、会话拆分统计、缓存命中明细、多币种费用、CSV/JSON 导出与插件扩展。提供 macOS/Windows/Linux 安装包及 npm CLI。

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

- 覆盖 59+ AI 编程工具的用量、限额与会话明细读取
- 多设备实时同步：自托管 hub、Node CLI hub 或 Cloudflare Worker
- 多种呈现形态：刘海面板、Edge Dock、菜单栏、悬浮气泡、原生小组件
- 本地优先、隐私声明：提示词与源码不上传，支持 CSV/JSON 导出

## 适用场景

- 在多台机器上统一查看各 AI 编程工具的 token 消耗与费用
- 监控多个账号的额度窗口与重置时间
- 按项目、模型或会话统计和归档用量历史

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L21: A desktop app that shows live token usage and AI Tool Limits across 59+ AI coding tools — Claude Code, Codex, Curso
> L130: Most usage monitors are useful on the machine they run on. Token Monitor is built for multi-device work: each devi
> L178: - **Self-hosted sync backend** — in-widget hub, Node CLI hub, or Cloudflare Worker

## 星数曲线

```mermaid
xychart-beta
    title "Javis603/token-monitor 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 3836 --> 5101
    line [3941, 3963, 3988, 4029, 4061, 4088, 4106, 4131, 4149, 4180, 4244, 4272, 4287, 4315, 4338, 4375, 4408, 4543, 4676, 4750, 4792, 4850, 4891, 4912, 4938, 4963, 4996]
```

2026-11-28 3,941 → 2026-12-27 4,996（+1,055）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fb7861611c81` · [字段定义](../../DATASET.md)*
