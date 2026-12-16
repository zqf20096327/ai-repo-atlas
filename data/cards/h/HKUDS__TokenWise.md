# HKUDS/TokenWise

⭐ 2,299 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/HKUDS/TokenWise) · 组织维护 · 中文 README

**给 AI Agent 削减上下文 token 的自进化插件**

作为插件嵌入 Claude Code、Codex、GitHub Copilot CLI 等 9 个编码 Agent 及任意 shell，在模型读取前裁剪命令输出与日志中的冗余信息，保留任务关键上下文，并从真实工作流中学习裁剪规则、跨 Agent 共享。每次回答末尾展示节省的 token 数，支持 recall 取回被裁剪原文、dashboard 可视化统计。本地运行，原文 14 天后删除；学习环节会将记录的输出发给该 Agent 自己的模型提供方。要求 Node.js 22 与 pnpm，支持 macOS 和 Linux。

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

- 在上下文进入模型前裁剪冗余输出，保留任务关键信息
- 从真实工作流自学习裁剪规则，可跨 Agent 共享
- 每条回答实时展示节省 token 数，支持统计面板与报告
- 被裁剪的原文可按 id 取回（recall），14 天后本地删除

## 适用场景

- 长周期多模块代码库的 Agent 编程中压缩 token 消耗
- 长文档问答场景下减少重复历史带来的上下文成本
- 为已有编码 Agent 批量安装并验证 token 优化集成

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L51: ## 🤖 Drop-In Plugin for the Agents You Already Use
> L137: |Agent|Context on demand|Learning from inside the agent|
> L148: |Any agent or shell|`tokenwise run`, recall over MCP|`tokenwise learn`|

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/TokenWise 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2289 --> 2300
    line [2290, 2292, 2293, 2295, 2296, 2295, 2294, 2295, 2296, 2295, 2296, 2297, 2299]
```

2026-11-25 2,290 → 2026-12-16 2,299（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `2bc320897dc7` · [字段定义](../../DATASET.md)*
