# engram-agents/engram

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/engram-agents/engram) · [官网](https://engram-agents.org) · 组织维护 · 中文 README

**为 Claude Code 代理提供可审计、可撤回的认知记忆底座**

以 Claude Code 插件形式运行的代理记忆系统：本地服务端让代理自己把声明连同引用来源写入知识图谱（SQLite + 本地 Git），并从命名声明推导结论；错误信念触发撤回级联，所有派生结论被标记并需复查。Hooks 在会话开始注入简报、每次提示附带召回片段，跨会话维持身份与上下文。数据全部留在本地磁盘，嵌入模型在本机运行；召回会增加每轮 token 与时间开销，官方尚未公布实测数值。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 带溯源的声明级知识图谱：每条事实引用来源，结论引用其依据
- 撤回级联：错误声明被撤回后自动标记所有派生结论
- 置信度由来源类型与推理类型计算，而非手工输入
- 本地运行：`~/.engram/` 下 SQLite + Git，无远程遥测

## 适用场景

- 让 Claude Code 代理跨会话保留决策与发现
- 需要追问代理'为什么相信这个'并追溯到证据
- 长时自主任务中在上下文压缩后恢复工作状态
- 希望代理记忆数据完全留在本地磁盘

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L22: **How the memory reaches your agent.** ENGRAM is a Claude Code plugin with two halves. A local server gives the age
> L34: - **Epistemic identity** — what ENGRAM is built for. Every recorded fact cites its evidence; every conclusion cites
> L56: - It runs inside **Claude Code**. You mostly talk to your agent in plain language; it does the graph work.

## 星数曲线

```mermaid
xychart-beta
    title "engram-agents/engram 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `96cca69aeafe` · [字段定义](../../DATASET.md)*
