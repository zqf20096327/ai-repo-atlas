# xuzhougeng/wisp-science

⭐ 1,102 · Rust · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/xuzhougeng/wisp-science) · [官网](http://wispscience.com/) · 个人维护 · 中文 README

**本地优先的桌面 AI 科研工作台，管数据与计算留痕**

面向科研人员的本地优先桌面应用：在单一项目中完成文献检索、Python/R 持久内核计算、查询约 80 个科学数据库（内置 MCP 服务器），并保留图表、运行记录、决策与草稿的完整轨迹。模型自备（OpenAI 兼容或 Anthropic），可经 ACP 驱动 Codex/Claude Code；支持注册本地/WSL/SSH 远程主机提交长任务，密钥存于 OS keyring。数据与凭证留在本机。桌面端为 Tauri 构建，另提供安装包；早期 SwiftUI/WinUI/GPUI 客户端已退役。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器接入 PubMed、GEO 等约 80 个科学数据库
- 持久 Python/R 内核，每会话独立隔离内核
- 注册本地/WSL/SSH 主机，探测硬件并提交带实时日志的长任务
- Evidence Capsules 固化稿件修订，支持加密手动同步

## 适用场景

- 在本地完成 RNA-seq 等生物信息学分析并留存可复现轨迹
- 自带 API key 接入模型驱动科研 agent 执行分析任务
- 通过 SSH 把长计算任务提交到远程服务器并跟踪日志

## 场景标签

`科研工具` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: **The open-source, local-first AI research workbench.**
> L23: Search the literature, run Python and R, query ~80 scientific databases, and
> L33: Bring OpenAI-compatible or Anthropic models, or drive Codex / Claude Code over

## 星数曲线

```mermaid
xychart-beta
    title "xuzhougeng/wisp-science 星数(近 21 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1074 --> 1105
    line [1076, 1077, 1078, 1079, 1080, 1081, 1083, 1085, 1086, 1087, 1088, 1089, 1091, 1092, 1095, 1099, 1100, 1101, 1100, 1103, 1102]
```

2026-11-17 1,076 → 2026-12-16 1,102（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `cead09cd3e18` · [字段定义](../../DATASET.md)*
