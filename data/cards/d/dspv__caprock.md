# dspv/caprock

⭐ 56 · Go · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/dspv/caprock) · [官网](https://caprock.dev) · 个人维护

**编码 agent 会话的本地桌面管理与成本追踪应用**

开源（Apache-2.0）桌面应用，在 macOS/Windows/Linux 上将 Claude Code、Codex、OpenCode、Gemini CLI 等编码 agent 会话集中到标签页与分屏中运行和追踪：按仓库统计 API 列价估算的花费、显示订阅计划用量余量、保存可搜索的历史会话、捕获权限请求通知、对重复工具调用发出循环告警。附带 `caprock mcp` 只读 MCP 服务器与 Claude Code 插件，支持手机配对远程审批；数据存于本地 SQLite，无账号无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 会话并排运行：标签页、分屏、按项目与 git worktree 组织
- 按仓库/服务以 API 列价估算成本并显示 Claude/Codex 计划限额预警
- 权限请求可在应用卡片、通知、菜单栏或手机上批准
- `caprock mcp` 让 MCP 客户端只读访问会话、成本与 CI 数据

## 适用场景

- 同时开多个 Claude Code/Codex 会话并统一管理审批
- 按仓库追踪 agent 花费与订阅计划限额余量
- 保留超过 Claude Code 30 天清理期限的会话历史
- 通过手机远程批准或继续 agent 会话

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: Caprock is a free, open-source (Apache-2.0) desktop app for macOS, Windows and Linux that runs and tracks every
> L105: - **Your agents can ask it.** `caprock mcp` lets Claude Code, Codex or any MCP
> L120: Caprock is a desktop app; under it runs a local daemon that also serves a

## 星数曲线

```mermaid
xychart-beta
    title "dspv/caprock 星数(近 16 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 31 --> 59
    line [39, 40, 41, 33, 41, 42, 44, 47, 49, 50, 51, 53, 54, 57, 56, 56]
```

2026-10-31 39 → 2026-12-03 56（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `8138262c3a18` · [字段定义](../../DATASET.md)*
