# trailhq/Trail-Code

⭐ 11,876 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/trailhq/Trail-Code) · [官网](https://trailhq.com/trail-code) · 组织维护

**给团队所有编码 Agent 提供共享代码图谱与决策记忆的 CLI**

npm 分发的 CLI 工具，为编码 Agent 提供两层共享上下文：一是用 tree-sitter 解析仓库生成的 graft map（文件/函数/调用关系图谱，无模型、无 API key、确定性构建并随代码变更刷新）；二是从会话中自动保存的 learnings（团队决策与经验），按个人/仓库/团队三处存放，仓库级随代码提交。通过 hooks 注入 prompt、经 MCP 提供工具，并在 PR 前用 trail check 比对变更与已有决策。README 自述基准数据：SWE-bench Verified 33/50 对 27/50、162 次运行节省 32% 成本与 60% 时间（自报数字）。需 Node 22.3+（20.16 亦可）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tree-sitter 解析的 graft map：24 种语言的符号与调用关系图谱，无需模型与网络
- learnings 机制：从会话自动保存决策，随代码提交，新人克隆即得
- hooks/MCP 双通道接入 Claude Code、Codex、Cursor 等 Agent
- trail check 在 PR 前标记与团队既有决策冲突的变更

## 适用场景

- 让编码 Agent 跳过重复探索，直接定位相关文件与函数
- 把团队的实现决策沉淀下来，避免队友的 Agent 走回头路
- 多 Agent（Claude Code/Cursor/Codex）共用一份代码上下文

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Trail-code gives Claude Code, Cursor, Codex and other coding agents a map of your code, and what your team has learn
> L56: 1. **The graft map: your code.** `trail init` parses your repo with tree-sitter into a map of every file, function 
> L110: - **The right code with every prompt.** In Claude Code, hooks add the matching files and functions to each prompt,

## 星数曲线

```mermaid
xychart-beta
    title "trailhq/Trail-Code 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 11417 --> 11909
    line [11458, 11487, 11506, 11525, 11539, 11550, 11565, 11577, 11586, 11626, 11644, 11669, 11684, 11745, 11760, 11771, 11780, 11786, 11799, 11804, 11822, 11836, 11840, 11850, 11858, 11864, 11868]
```

2026-11-25 11,458 → 2026-12-24 11,868（+410）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `44345744aafb` · [字段定义](../../DATASET.md)*
