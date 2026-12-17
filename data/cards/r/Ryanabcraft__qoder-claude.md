# Ryanabcraft/qoder-claude

⭐ 8 · JavaScript · MIT · 推送 2026-11-20 · [GitHub](https://github.com/Ryanabcraft/qoder-claude) · [官网](https://ryanabcraft.github.io/qoder-claude/) · 个人维护

**在 Qoder 模型上运行 Claude Code 的本地 API 桥接**

本地运行的 Anthropic 兼容 API 桥接服务：保留 Claude Code 的工具、提示与快捷键，把模型流量转发到用户的 Qoder 计划。提供 qclaude CLI 启动桥接、仪表盘与 Claude Code；支持多账号配额查询与自动故障切换、1M 上下文、Exa/DuckDuckGo 网页搜索、可选的本地压缩代理与截图视觉引擎。安装器在缺失时安装 Node、Qoder CLI 与 Claude Code；另暴露 OpenAI 兼容端点供 Cursor、OpenBot 等工具接入。更新前会询问用户。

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

- 本地 Anthropic 兼容 API，将 Claude Code 流量转发至 Qoder 计划
- 多账号配额读取与 403/429/配额耗尽时的自动故障切换
- 内建 Exa/DuckDuckGo 网页搜索与 web_fetch 页面抓取，无需 API key
- OpenAI 兼容端点与仪表盘（账号、路由、分析、用量）

## 适用场景

- 让 Claude Code 通过 Qoder 计划驱动日常编码会话
- 在多个 Qoder 账号间自动切换以应对配额限制
- 为 Cursor/OpenBot 等工具提供 OpenAI 兼容本地端点
- 通过仪表盘查看额度消耗、燃烧速率与预测

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: Run **Claude Code** on **Qoder** models. A local Anthropic-compatible API that keeps your tools,
> L20: Claude Code  →  qoder-claude  →  api1.qoder.sh

## 星数曲线

```mermaid
xychart-beta
    title "Ryanabcraft/qoder-claude 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-29", "2026-12-05", "2026-12-16", "2026-12-17"]
    y-axis "stars" 3 --> 9
    line [4, 5, 6, 7, 8, 8]
```

2026-11-18 4 → 2026-12-17 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-21 · 置信度 high · 依据 README sha `2dfebff80ec9` · [字段定义](../../DATASET.md)*
