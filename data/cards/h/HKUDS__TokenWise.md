# HKUDS/TokenWise

⭐ 2,304 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/HKUDS/TokenWise) · 组织维护 · 中文 README

**为 9 种编程 Agent 压缩上下文、统计并节省 token 的插件**

以插件形式接入 Claude Code、Codex、GitHub Copilot CLI 等九种编程 Agent 及任意 shell，在工具输出进入模型前裁剪冗余内容，支持从被裁剪输出中回读原文的召回机制，并通过学习真实工作流生成自定义过滤规则。每次回答末尾展示节省的 token 数与百分比，提供 dashboard、report、teach、learn 等命令。所有数据留在本地，原始记录 14 天后删除。需 Node.js 22 与 pnpm，可用 npm 全局安装后逐 Agent 接入。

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

- 裁剪工具输出并保留原文召回（tokenwise recall）
- 从真实工作流中学习过滤规则（tokenwise teach/learn）
- 每次回答展示节省的 token 数与百分比
- 覆盖 pi、OpenCode 等在内的九种 Agent 与任意 shell

## 适用场景

- 长周期软件工程中降低 Agent 的 token 开销
- 长文档问答场景压缩上下文
- 统计各 Agent、各会话的 token 节省明细

## 场景标签

`编码 Agent` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L44: - ✂️ **Read less. Keep what matters.**
> L56: ## 🤖 Drop-In Plugin for the Agents You Already Use
> L153: |Any agent or shell|`tokenwise run`, recall over MCP|`tokenwise learn`|

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/TokenWise 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2289 --> 2304
    line [2290, 2292, 2293, 2295, 2296, 2295, 2294, 2295, 2296, 2295, 2296, 2297, 2299, 2303]
```

2026-11-25 2,290 → 2026-12-17 2,303（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `2c3a586259ad` · [字段定义](../../DATASET.md)*
