# HKUDS/TokenWise

⭐ 2,309 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/HKUDS/TokenWise) · 组织维护 · 中文 README

**为 AI 编码 agent 裁剪上下文的 token 节省工具**

TokenWise 是一个接入现有编码 agent 的上下文优化工具：在工具输出进入模型前裁剪冗余内容，保留任务关键信息，并支持从被裁剪的原文中召回；可从真实工作流中学习过滤规则，跨 agent 复用策略。以插件形式适配 Claude Code、Codex、OpenCode、pi 等 9 个 agent 及任意 shell，实时显示每次响应的 token 节省量。基于 Node.js 22 与 pnpm 构建，仅在 macOS 与 Linux 可用；不同 agent 的集成深度存在差异。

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

- 以插件形式接入 9 个 agent 与任意 shell
- 被裁剪的原文可按 ID 召回并支持日志内搜索
- 从真实工作流学习过滤规则，跨 agent 共享
- 实时统计每次响应与累计的 token 节省量

## 适用场景

- 在大型多模块代码库上运行长周期 agent 任务时降低 token 消耗
- 对长文档问答场景压缩上下文
- 统计并查看团队使用 agent 的 token 节省报表

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L62: ## 🤖 Drop-In Plugin for the Agents You Already Use
> L160: |Any agent or shell|`tokenwise run`, recall over MCP|`tokenwise learn`|
> L50: - ✂️ **Read less. Keep what matters.**

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/TokenWise 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2288 --> 2312
    line [2290, 2292, 2293, 2295, 2296, 2295, 2294, 2295, 2296, 2295, 2296, 2297, 2299, 2303, 2304, 2306, 2307, 2308, 2307, 2310, 2310]
```

2026-11-25 2,290 → 2026-12-24 2,310（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `96374fb54d69` · [字段定义](../../DATASET.md)*
