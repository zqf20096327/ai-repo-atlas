# Javis603/token-monitor

⭐ 4,408 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Javis603/token-monitor) · [官网](http://javis-ai.com/token-monitor/) · 个人维护 · 中文 README

**桌面应用：跨 57+ AI 编码工具追踪 token 用量、费用与额度**

本地优先的桌面应用，读取各 AI 编码工具的本地日志，聚合展示 token 用量、费用、额度窗口与会话明细，覆盖 Claude Code、Codex、Cursor、OpenCode 等 57+ 工具；支持多设备实时同步（hub + Server-Sent Events、iCloud、自托管后端），提供 macOS 刘海面板、Edge Dock、菜单栏、悬浮气泡与原生小组件等展示面，并可导出 CSV/JSON。数据默认留在本机，提示词与源码不上传；插件 API 为实验性且未沙箱。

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

- 读取 57+ AI 编码工具的本地日志并做用量/费用/额度聚合
- 多设备实时同步：hub、Node CLI、Cloudflare Worker、iCloud，含无头 agent
- 多种桌面展示面：刘海面板、屏幕边缘 Dock、菜单栏、悬浮气泡、macOS 原生小组件
- 会话明细按 prompt/reply 拆分，含缓存命中统计与多币种费用

## 适用场景

- 同时用多台设备多个 AI 编码工具时统一查看 token 用量与额度
- 跟踪各工具订阅/额度重置窗口与余额变化
- 按项目、模型、设备维度统计 AI 编码成本并导出到表格或 Grafana

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L21: A desktop app that shows live token usage and AI Tool Limits across 57+ AI coding tools — Claude Code, Codex, Curso
> L25: Token usage, AI Tool Limits and session details from the AI coding tools and providers you already use:
> L128: Most usage monitors are useful on the machine they run on. Token Monitor is built for multi-device work: each devi

## 星数曲线

```mermaid
xychart-beta
    title "Javis603/token-monitor 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 3656 --> 4476
    line [3724, 3741, 3751, 3763, 3784, 3808, 3832, 3879, 3922, 3941, 3963, 3988, 4029, 4061, 4088, 4106, 4131, 4149, 4180, 4244, 4272, 4287, 4315, 4338, 4375, 4408]
```

2026-11-18 3,724 → 2026-12-17 4,408（+684）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `676c560f33fc` · [字段定义](../../DATASET.md)*
