# HKUDS/TokenWise

⭐ 2,311 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/HKUDS/TokenWise) · 组织维护 · 中文 README

**为 AI agent 上下文瘦身以节省 token 的插件**

以插件形式接入九种编码 agent（Claude Code、Codex、OpenCode、pi 等）及任意 shell：在工具输出进入模型前修剪冗余内容，支持压缩后的原文召回（recall）、按工作流自学习的过滤规则（learn/teach）、代码地图复用查找（lean），并在每次回答末尾展示节省的 token 数，提供 saved/dashboard/report 等统计命令。数据全部留在本机，原始输出 14 天后删除。支持 macOS 与 Linux，需 Node.js 22 与 pnpm 手动构建；不同 agent 的集成深度不同（in-process/hooks/MCP recall）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九个 agent 与任意 shell 的 drop-in 接入，含各 agent 适配器与 skill 命令
- 修剪后的输出可凭 id 召回原文，支持按查询定位最后匹配
- 从真实工作流学习过滤规则，规则可列出/开关/回滚
- 每次响应实时展示节省量，提供 terminal 像素罐与浏览器 dashboard

## 适用场景

- 长周期软件工程中降低多模块代码库的上下文成本
- 长文档与历史对话的深度问答场景压缩上下文
- 统计并排查各 agent/会话的 token 花费与节省情况

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L64: ## 🤖 Drop-In Plugin for the Agents You Already Use
> L52: - ✂️ **Read less. Keep what matters.**
> L162: |Any agent or shell|`tokenwise run`, recall over MCP|`tokenwise learn`|

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/TokenWise 星数(近 21 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2293 --> 2312
    line [2295, 2296, 2295, 2294, 2295, 2296, 2295, 2296, 2297, 2299, 2303, 2304, 2306, 2307, 2308, 2307, 2310, 2309, 2310, 2311, 2311]
```

2026-11-30 2,295 → 2026-12-29 2,311（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3cde680a4326` · [字段定义](../../DATASET.md)*
