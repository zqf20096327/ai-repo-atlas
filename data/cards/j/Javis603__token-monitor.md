# Javis603/token-monitor

⭐ 5,143 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Javis603/token-monitor) · [官网](http://javis-ai.com/token-monitor/) · 个人维护 · 中文 README

**给多设备开发者的 AI 编码工具 Token 用量与成本监控桌面应用**

本地优先的桌面应用，读取各 AI 编码工具在本机的日志与数据库，汇总展示 59+ 工具（Claude Code、Codex、Cursor 等）的 token 用量、费用、额度窗口与会话明细，支持按工具/设备/模型/项目/会话拆分。单设备无需服务器即可运行；多设备通过自托管 hub（Node CLI 或 Cloudflare Worker）经 SSE 近实时同步。以 Homebrew Cask、GitHub Releases 安装包和 npm CLI 提供，附实验性插件 API。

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

- 读取本地日志追踪 59+ AI 编码工具的 token 用量、成本与额度
- 多设备实时同步，支持自托管 hub（Node CLI / Cloudflare Worker）
- 多种界面形态：MacBook 刘海面板、屏幕边缘停靠、菜单栏、悬浮气泡、原生 macOS 小组件
- 本地归档已删除会话的用量历史，导出 CSV/JSON

## 适用场景

- 在多台机器上统一查看各 AI 编码工具的用量与额度
- 监控多个账户的订阅额度消耗与重置时间
- 按项目、模型、会话统计 token 花费并导出分析

## 场景标签

 · 领域:开发者工具/LLM 用量监控

## 证据(README 行号)

> L7:  One live dashboard for every AI coding tool, synced across every machine.
> L22: A desktop app that shows live token usage and AI Tool Limits across 59+ AI coding tools — Claude Code, Codex, Curso
> L131: Most usage monitors are useful on the machine they run on. Token Monitor is built for multi-device work: each devi

## 星数曲线

```mermaid
xychart-beta
    title "Javis603/token-monitor 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 3873 --> 5258
    line [3988, 4029, 4061, 4088, 4106, 4131, 4149, 4180, 4244, 4272, 4287, 4315, 4338, 4375, 4408, 4543, 4676, 4750, 4792, 4850, 4891, 4912, 4938, 4963, 4996, 5030, 5143]
```

2026-12-01 3,988 → 2026-12-30 5,143（+1,155）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5494ed9423d5` · [字段定义](../../DATASET.md)*
