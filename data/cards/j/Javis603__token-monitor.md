# Javis603/token-monitor

⭐ 4,244 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Javis603/token-monitor) · [官网](http://javis-ai.com/token-monitor/) · 个人维护 · 中文 README

**跨 56+ AI 编码工具的本地桌面用量监控器，多设备同步**

读取本机各 AI 编码工具的日志与数据库（如 ~/.claude/、~/.codex/），汇总 token 用量、费用、配额窗口与会话明细，并按工具、设备、模型、会话、项目维度展示历史趋势；通过 SSE 推送实现多设备近实时同步，支持自托管 hub、Cloudflare Worker、无桌面环境的 headless agent 与 iOS 小组件。数据本地优先保存，提示词与源码内容不上传；以桌面应用分发于 macOS/Windows/Linux，界面覆盖刘海面板、屏幕边缘、菜单栏、系统托盘与原生小组件。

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

- 读取 56+ AI 编码工具的本地日志，实时追踪 token 用量与生成速率
- 检测各 provider 的会话/日/周/账单/额度窗口，支持多账户与一键切换 Codex 账户
- 多设备同步：自托管 hub、Node CLI、Cloudflare Worker，另有无桌面 headless agent
- 用量导出为 CSV+JSON，可对接 Obsidian/Grafana/脚本

## 适用场景

- 同时用多台机器多个 AI 编码工具时集中查看用量与费用
- 监控各 provider 的额度窗口避免用量中断
- 在服务器/SSH 环境通过 headless agent 上报用量
- 导出用量数据做自定义分析或看板

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L20: A desktop app that shows live token usage and AI Tool Limits across 56+ AI coding tools — Claude Code, Codex, Curso
> L121: Most usage monitors are useful on the machine they run on. Token Monitor is built for multi-device work: each devi
> L167: - **Self-hosted sync backend** — in-widget hub, Node CLI hub, or Cloudflare Worker

## 星数曲线

```mermaid
xychart-beta
    title "Javis603/token-monitor 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3611 --> 4301
    line [3668, 3682, 3695, 3701, 3712, 3724, 3741, 3751, 3763, 3784, 3808, 3832, 3879, 3922, 3941, 3963, 3988, 4029, 4061, 4088, 4106, 4131, 4149, 4180, 4244, 4244]
```

2026-11-12 3,668 → 2026-12-11 4,244（+576）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `e63628c22331` · [字段定义](../../DATASET.md)*
