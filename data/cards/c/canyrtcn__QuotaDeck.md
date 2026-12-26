# canyrtcn/QuotaDeck

⭐ 5 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/canyrtcn/QuotaDeck) · 个人维护

**跨平台桌面应用：统一监控 14 个 AI 平台的订阅与 API 配额**

用 Tauri v2、Rust 与 React 构建的桌面应用，覆盖 Windows/macOS/Linux，通过原生窗口与系统托盘 popover 展示滚动 5 小时/每周订阅窗口、编码计划用量与按量付费 API 余额。零配置本地发现机制读取 codex/claude/gemini/qwen 等 CLI 会话凭据与环境变量，也支持手动录入。零遥测，凭据与 48 点用量历史仅存本机（0600 权限），支持英语/土耳其语切换、明暗主题与代理 TLS 证书，经 GitHub Releases 应用内更新。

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

- 自动读取本地 CLI 会话凭据与环境变量实现零配置发现
- 14 个平台配额统一面板与系统托盘快速预览
- 本地优先：零遥测，凭据与用量历史不出设备
- 支持英语/土耳其语双语、明暗主题与自定义代理 TLS 证书

## 适用场景

- 同时使用多个 AI 编码订阅时统一查看剩余配额与重置时间
- 管理 OpenRouter/DeepSeek 等 API 余额与花费
- 不额外消耗 API 配额地查询订阅用量

## 场景标签

 · 领域:开发者工具/AI 用量监控

## 证据(README 行号)

> L10: **Unified AI Subscription & API Quota Monitor** — a lightweight, privacy-first, cross-platform desktop app for Wind
> L12: Track rolling 5-hour and weekly subscription windows, coding plans, and pay-as-you-go API credit balances across 14

## 星数曲线

```mermaid
xychart-beta
    title "canyrtcn/QuotaDeck 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-17 3 → 2026-12-26 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `07c0b0726bcc` · [字段定义](../../DATASET.md)*
