# HKUDS/TokenWise

⭐ 2,306 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/HKUDS/TokenWise) · 组织维护 · 中文 README

**为 9 个 AI Agent 压缩工具输出、节省 token 的上下文优化插件**

以 drop-in 插件与 CLI 形式运行的上下文优化工具：在 Claude Code、Codex、GitHub Copilot CLI、OpenCode 等 9 个 agent 及任意 shell 中裁剪工具输出、压缩上下文并支持按 id 召回被裁剪的原文；从真实使用中学习过滤规则并跨 agent 共享策略；每次回答展示节省的 token 数量与百分比，提供 dashboard、report、doctor 等命令。数据默认留在本地，原文 14 天后删除。要求 Node.js 22 与 pnpm，支持 macOS 与 Linux。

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

- 支持 9 个 agent 与任意 shell 的 drop-in 集成（hooks、in-process、MCP 等方式）
- 压缩后的输出可按 id 召回原文，本地保存 14 天
- 从真实工作流学习过滤规则，可用 tokenwise teach/learn 管理
- 每次回答展示 token 节省数与百分比，含 saved/dashboard/report 统计命令

## 适用场景

- 在多 agent 编码工作流中减少重复文件读取与日志带来的 token 消耗
- 长上下文问答场景下压缩历史与文档内容
- 跨团队共享已验证的上下文优化规则

## 场景标签

 · 领域:LLM 基础设施/上下文优化

## 证据(README 行号)

> L57: ## 🤖 Drop-In Plugin for the Agents You Already Use
> L154: |Any agent or shell|`tokenwise run`, recall over MCP|`tokenwise learn`|
> L175: |`tokenwise run -c '<command>'`|run any command through TokenWise|

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/TokenWise 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2289 --> 2307
    line [2290, 2292, 2293, 2295, 2296, 2295, 2294, 2295, 2296, 2295, 2296, 2297, 2299, 2303, 2304, 2306]
```

2026-11-25 2,290 → 2026-12-19 2,306（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b17daa3bfcd8` · [字段定义](../../DATASET.md)*
