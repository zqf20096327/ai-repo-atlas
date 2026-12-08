# rizalkr/agy-setup

⭐ 39 · JavaScript · 推送 2026-12-01 · [GitHub](https://github.com/rizalkr/agy-setup) · 个人维护

**为 Antigravity CLI/IDE 提供省 token 的配置包：9 种编排预设与 42 技能库**

面向 Google Antigravity（CLI/App/IDE）的可移植配置集：通过 9 个 Orchestrator 预设（Argon/Neon/Carbon 系列）分别指定规划与执行模型及上下文压缩阈值；保持全局 mcp_config.json 为空以避免工具 schema 注入，MCP 服务器按项目配置；提供全局 skill-router 按需加载 42 个分类技能、Context Guardian 自动压缩建议器，以及读取本地 transcript.jsonl 的零依赖 token 用量统计 CLI。提供 agent 驱动、Bash 与 PowerShell 三种安装路径，非破坏式覆盖（自动备份）。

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

- 9 个预设按系列与质量档分别指定规划/执行模型与压缩阈值
- 全局 skill-router 按需加载 42 个分类技能（8 类）
- Context Guardian 监控步数与 token 阈值并生成 /compact 命令
- agy-token-stats 统计 token 用量、缓存命中率与压缩前后对比

## 适用场景

- 为 Antigravity CLI/IDE 快速套用省 token 的编排配置
- 在多台机器间同步一致的 agent 编码设置
- 按 token/credit 预算选择不同质量档位
- 追踪本地 CLI/IDE 的 token 消耗与压缩行为

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A portable, token-disciplined configuration for **Google Antigravity (CLI, App, and IDE)** across **Windows, macOS, 
> L23: 1. **Orchestrator Mode (Plan-Execute)**:
> L32: 4. **Global Skill Router + Categorized Skill Library (42 Skills)**:

## 星数曲线

```mermaid
xychart-beta
    title "rizalkr/agy-setup 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 11 --> 41
    line [13, 15, 34, 37, 38, 39, 39]
```

2026-11-25 13 → 2026-12-08 39（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3c091a401acc` · [字段定义](../../DATASET.md)*
