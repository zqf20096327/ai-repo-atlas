# trailhq/Trail-Code

⭐ 11,799 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/trailhq/Trail-Code) · [官网](https://trailhq.com/trail-code) · 组织维护

**为团队编码 agent 提供共享代码图谱与会话记忆的 CLI**

Trail-code（前身为 graft）是一个 CLI 工具，为 Claude Code、Cursor、Codex 等编码 agent 提供两部分能力：一是用 tree-sitter 在本机解析仓库生成的代码图谱（graft map），覆盖文件、函数与调用关系，支持 24 种语言、无模型无 API key；二是 learnings——从用户与 agent 的会话中保存的团队决策与经验，按个人、仓库、团队三级存储。通过 hooks 与 MCP 把图谱内容注入各 agent 的提示。README 自报基准：162 次运行中工具调用减少 46%、时间减少 60%，SWE-bench Verified 50 题解决数从 27 升至 33。需 Node 22.3+，团队工作区功能标注为 soon。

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

- tree-sitter 解析的代码图谱：文件/函数/调用关系，24 种语言，确定性、无模型、无网络
- 从会话中自动保存 learnings，分个人（~/.trail）、仓库（.trail/ 提交）、团队三级
- 通过 Claude Code hooks、MCP 工具与指令文件接入多种编码 agent
- trail check 在 PR 前比对仓库 learnings，提示与既有决策冲突的改动

## 适用场景

- 让 agent 跨会话记住团队在代码上的决策，避免重复探索
- 新成员的 agent 直接从队友已有的 learnings 起步
- 在 PR 前检查改动是否推翻了团队此前的决定

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### The self-learning context layer for coding agents.
> L56: 1. **The graft map: your code.** `trail init` parses your repo with tree-sitter into a map of every file, function 

## 星数曲线

```mermaid
xychart-beta
    title "trailhq/Trail-Code 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 11262 --> 11847
    line [11310, 11320, 11333, 11345, 11356, 11404, 11444, 11458, 11487, 11506, 11525, 11539, 11550, 11565, 11577, 11586, 11626, 11644, 11669, 11684, 11745, 11760, 11771, 11780, 11786, 11799]
```

2026-11-17 11,310 → 2026-12-16 11,799（+489）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `f61ee66e7dff` · [字段定义](../../DATASET.md)*
