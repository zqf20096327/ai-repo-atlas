# Javis603/token-monitor

⭐ 4,287 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Javis603/token-monitor) · [官网](http://javis-ai.com/token-monitor/) · 个人维护 · 中文 README

**监测 56+ AI 编码工具 token 用量、成本与额度的多设备同步桌面应用**

一款本地优先的桌面应用，读取本机各 AI 编码工具的本地日志与转录文件，汇总展示 token 用量、成本、额度窗口与会话明细，支持按工具/设备/模型/会话/项目分解，并通过自建 hub（SSE、Node CLI、Cloudflare Worker）实现多设备近实时同步。覆盖 Claude Code、Codex、Cursor、GitHub Copilot 等 56+ 工具，提供刘海面板、菜单栏、屏幕边缘停靠、浮动气泡、macOS 原生小组件等多种展示面，支持 CSV/JSON 导出与自托管同步后端。单设备使用无需服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本地日志追踪 56+ AI 编码工具的 token 用量与成本
- 基于 hub 的多设备实时同步（SSE/iCloud/自托管 Worker）
- AI Tool Limits 额度检测：会话/日/周/计费/credits 窗口
- 多展示面：刘海面板、菜单栏、Edge Dock、浮动气泡、macOS 小组件

## 适用场景

- 我在多台机器上使用不同 AI 编码工具，想在一个面板看总用量和成本
- 需要监控多个账号的额度消耗和重置时间
- 想把用量数据导出 CSV 供 Grafana 或表格分析
- 关注隐私，希望用量统计不离开本机

## 场景标签

 · 领域:开发者工具/AI 用量监控

## 证据(README 行号)

> L20: A desktop app that shows live token usage and AI Tool Limits across 56+ AI coding tools — Claude Code, Codex, Curso
> L121: Most usage monitors are useful on the machine they run on. Token Monitor is built for multi-device work: each devi
> L166: - **Local-first** — no servers needed for single-device use

## 星数曲线

```mermaid
xychart-beta
    title "Javis603/token-monitor 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 3623 --> 4331
    line [3682, 3695, 3701, 3712, 3724, 3741, 3751, 3763, 3784, 3808, 3832, 3879, 3922, 3941, 3963, 3988, 4029, 4061, 4088, 4106, 4131, 4149, 4180, 4244, 4272]
```

2026-11-13 3,682 → 2026-12-12 4,272（+590）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `46dd7d4ee23c` · [字段定义](../../DATASET.md)*
