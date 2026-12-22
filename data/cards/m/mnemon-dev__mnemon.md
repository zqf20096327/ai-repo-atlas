# mnemon-dev/mnemon

⭐ 802 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/mnemon-dev/mnemon) · [官网](https://mnemon.dev) · 组织维护 · 中文 README

**给 AI agent 提供跨会话持久记忆的本地二进制工具**

Mnemon 是面向 LLM agent 的持久化记忆层，以四类图（时间/实体/语义/因果）组织知识，提供 remember、link、recall 三个原语和意图感知召回、重要性衰减、自动去重机制。采用 LLM-Supervised 模式：宿主 LLM 负责记忆判断，单一 Go 二进制负责确定性计算，无需额外 API key。提供 CLI 与内置 Web 工作台浏览记忆库，并通过 setup 命令向 Claude Code、Codex、Cursor 等十余个 agent 运行时部署技能与生命周期钩子。Windows 暂不支持 Agency 功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四图知识存储（时间/实体/语义/因果边）+ 意图感知召回 + 重要性衰减 + 自动去重
- 单一本地 Go 二进制，零 API key，宿主 LLM 作为监督者
- 一条 setup 命令适配十余个 agent 运行时（Claude Code/Codex/Cursor/ZCode/DeepSeek Harness 等）
- 内置本地 Web 工作台浏览记忆库与关系图

## 适用场景

- 让编码 agent 在多会话之间保留决策与上下文
- 在团队 agent 工作流中积累可复用的跨会话知识
- 本地浏览与检查 agent 记忆的关系图和活动记录

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L16:  LLM-supervised persistent memory for AI agents.
> L24: Mnemon gives your agent persistent, cross-session memory — a four-graph knowledge store with intent-aware recall, i
> L35: Most memory tools embed their own LLM inside the pipeline. Mnemon takes a different approach: **your host LLM is th

## 星数曲线

```mermaid
xychart-beta
    title "mnemon-dev/mnemon 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 727 --> 808
    line [733, 737, 746, 748, 750, 751, 752, 753, 755, 756, 759, 761, 766, 770, 771, 773, 775, 776, 779, 780, 792, 795, 798, 800, 802]
```

2026-11-23 733 → 2026-12-22 802（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `8c9a55affb4b` · [字段定义](../../DATASET.md)*
