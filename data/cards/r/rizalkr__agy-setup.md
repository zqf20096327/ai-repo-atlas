# rizalkr/agy-setup

⭐ 43 · TypeScript · 推送 2026-12-10 · [GitHub](https://github.com/rizalkr/agy-setup) · 个人维护

**为 Google Antigravity CLI/IDE 提供分档 Token 优化配置**

一套面向 Google Antigravity（CLI/App/IDE）的可移植配置，覆盖 Windows/macOS/Linux。核心机制：按模型家族（Argon/Neon/Carbon）与 Token/信用预算划分 9 个编排预设，分离 Planner 与 Executor 模型；全局 mcp_config.json 保持为空以避免 MCP 工具 schema 注入；Global Skill Router 按需从 64 技能库加载技能；Context Guardian 按预设阈值监控步数与 token 并提示 /compact；附 agy-token-stats 统计本地 token 用量。限制：依赖 Antigravity CLI v1.5.15–1.5.16，技能库偏向前端/全栈栈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个编排预设按模型家族与预算区分 Planner/Executor 模型
- 全局 MCP 配置为空，项目级 MCP 服务器按项目放置
- Skill Router + 分类技能库（64 个入门技能，10 类）
- Context Guardian 自动压缩建议与 token 用量统计 CLI

## 适用场景

- 在不同任务规模下为 Antigravity 选用不同的 Token/质量档位
- 多机器间迁移一致的 Antigravity 配置
- 限制未用 MCP 工具 schema 与技能对上下文的占用
- 统计每日/每周 token 用量与缓存命中率

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: # Antigravity (AGY) Token-Optimized CLI & IDE Setup
> L3: A portable, token-disciplined configuration for **Google Antigravity (CLI, App, and IDE)** across **Windows, macOS, 

## 星数曲线

```mermaid
xychart-beta
    title "rizalkr/agy-setup 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 13 --> 45
    line [15, 34, 37, 38, 39, 40, 41, 42, 43, 43]
```

2026-12-02 15 → 2026-12-31 43（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `6f1f2bce6e15` · [字段定义](../../DATASET.md)*
