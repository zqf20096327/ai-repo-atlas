# PrairieSparks/antigravity-hub

⭐ 14 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/PrairieSparks/antigravity-hub) · [官网](https://antigravity-hub-site.amplify.app) · 个人维护 · 中文 README

**为 Google Antigravity 提供上下文监控、代码审查与生态治理的控制中心**

以 MCP App 形式运行的模块化控制中心，包含统一 hub-daemon 监控核心与可插拔模块架构：上下文 6 维构成透视与跨会话累计用量统计（SQLite 本地库、Token/费用估算）、零依赖 Git Diff 的本地代码审查（8 条静态预检规则 + 隔离 Subagent 深度审查）、插件/MCP 生态治理与健康评分、场景预设与快照回滚。监控面板宣称 0 模型 Token 消耗，零第三方运行时依赖。可选客户端增强（本地壁纸）默认关闭，修改 app.asar 有破坏签名与账号风控风险；界面汉化自 v2.0.0 起已隔离禁开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 上下文监控与跨会话累计用量统计看板（Token/缓存命中率/估算费用）
- 零依赖 Git Diff 本地代码审查，8 条静态安全与质量预检
- 插件与 MCP 生态治理：健康评分、场景预设、快照与 CLI 回滚
- 可选跨会话自动接力（默认关闭，三档阈值引导写检查点续接）

## 适用场景

- 查看 Antigravity 会话的上下文构成与跨会话累计消耗账单
- 提交前对新增代码做本地安全与质量预检
- 管理已安装插件与 MCP 服务的启停和场景预设

## 场景标签

`代码审查` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L7: **专为 Google Antigravity 打造的模块化原生控制中心（MCP App & 统一 `hub-daemon` 监控核心）：3 大纯安全核心模块（上下文监控与记忆库 / 本地代码审查 / 生态治理）+ 可插拔模块管理 
> L35: |**1. 上下文监控与记忆库** `monitor`|核心常驻|对话变慢、缓存莫名击穿、上下文被什么占满看不清、跨会话累计消耗没总账|上下文 6 维构成透视（已挂载资产默认折叠降噪 + 一键前往治理）、**跨会话累计用量统计看板

## 星数曲线

```mermaid
xychart-beta
    title "PrairieSparks/antigravity-hub 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-30 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `6756f6766cee` · [字段定义](../../DATASET.md)*
