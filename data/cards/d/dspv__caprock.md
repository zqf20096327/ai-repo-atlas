# dspv/caprock

⭐ 63 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/dspv/caprock) · [官网](https://caprock.dev) · 个人维护

**统一运行和追踪多个编码 agent 会话及成本的开发者桌面应用**

Caprock 是一款 Apache-2.0 许可的桌面应用（macOS/Windows/Linux）加本地守护进程，将 Claude Code、Codex、OpenCode、Gemini CLI 等编码 agent 会话集中到标签页与分屏中运行和查看。它读取各 agent 写入的转录或遥测数据，按 API 牌价估算每个仓库的支出、显示订阅计划的用量上限，聚合 PR/CI 状态并支持从卡片、通知或手机批准权限请求。数据保存在本地 SQLite，无账号、无遥测；还提供 `caprock mcp` 只读接口、会话历史检索与成本报告命令。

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

- 多 agent 会话同屏运行与审批：标签页/分屏、菜单栏与手机端 Yes/No 批准
- 按 API 牌价估算每个仓库、每个服务的支出并预警计划用量上限
- PR 从 agent 到 release 的流水线视图，含 Fix CI/conflict with agent 入口
- 本地 SQLite 存储、环回访问、无账号无遥测；`caprock mcp` 提供只读 MCP 接口

## 适用场景

- 同时运行多个 Claude Code/Codex 会话并统一管理审批
- 监控订阅计划的用量上限和各仓库的 agent 花费
- 从 PR 列表发现 CI 失败或冲突后一键交给 agent 修复
- 突破官方 30 天清理限制，长期检索历史会话

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: Caprock is a free, open-source (Apache-2.0) desktop app for macOS, Windows and Linux that runs and tracks every
> L6: Claude Code, Codex, OpenCode and Gemini CLI session on your machine in one place: agents side by side in tabs,
> L122: Caprock is a desktop app; under it runs a local daemon that also serves a

## 星数曲线

```mermaid
xychart-beta
    title "dspv/caprock 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 30 --> 66
    line [33, 41, 42, 44, 47, 49, 50, 51, 53, 54, 57, 56, 59, 63, 63]
```

2026-11-07 33 → 2026-12-07 63（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `c88901c18fee` · [字段定义](../../DATASET.md)*
