# Javis603/token-monitor

⭐ 4,963 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Javis603/token-monitor) · [官网](http://javis-ai.com/token-monitor/) · 个人维护 · 中文 README

**跨设备同步的 AI 编码工具 token 用量与额度监控桌面应用**

读取本机 59+ 种 AI 编码工具的本地日志与数据库（如 ~/.claude/projects/、~/.codex/），汇总 token 用量、成本、AI Tool Limits 与会话明细，按工具/设备/模型/会话/项目拆分展示。单设备本地运行无需服务器；多设备通过 hub（内置、Node CLI 或 Cloudflare Worker）以 Server-Sent Events 同步。提供菜单栏、刘海面板、屏幕边缘浮条、macOS 原生小组件等界面形式，并带 CLI 与实验性插件 API。以 MIT 许可发布，通过 Homebrew Cask 或 GitHub Releases 安装。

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

- 读取 59+ 种 AI 编码工具的本地日志，无需登录采集数据
- hub + SSE 实现多设备近实时用量同步，支持自托管后端
- 提供 headless agent，可上报服务器/SSH/WSL 环境的用量
- 支持多账户额度检测、Codex 账户一键切换与 14 天额度历史

## 适用场景

- 在多台电脑上同步查看各家 AI 编码工具的 token 消耗和额度
- 按项目或模型统计 AI 编码成本并导出 CSV/JSON
- 在菜单栏或刘海实时盯紧各账户配额剩余和重置时间
- 保留被工具清理掉的旧会话用量历史做长期趋势分析

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L21: A desktop app that shows live token usage and AI Tool Limits across 59+ AI coding tools — Claude Code, Codex, Curso
> L176: - **Self-hosted sync backend** — in-widget hub, Node CLI hub, or Cloudflare Worker
> L208: |Claude|Claude|`~/.claude/projects/`, `~/.claude/transcripts/`|✅|✅|✅|

## 星数曲线

```mermaid
xychart-beta
    title "Javis603/token-monitor 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3818 --> 5067
    line [3922, 3941, 3963, 3988, 4029, 4061, 4088, 4106, 4131, 4149, 4180, 4244, 4272, 4287, 4315, 4338, 4375, 4408, 4543, 4676, 4750, 4792, 4850, 4891, 4912, 4938, 4963]
```

2026-11-27 3,922 → 2026-12-26 4,963（+1,041）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8136fa2c3b06` · [字段定义](../../DATASET.md)*
