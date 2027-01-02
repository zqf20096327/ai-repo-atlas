# lsliwko/session-master-kit

⭐ 19 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/lsliwko/session-master-kit) · [官网](https://arxiv.org/abs/2612.39690) · 个人维护

**多 AI 编码 agent 的会话编排工具：一主会话+共享任务账本**

零依赖的 Python 工具包，在单一代码库上协调多个 AI 编码会话：一个会话作为 master 持锁，为子 agent 写 brief、审阅结果并关闭任务；任务/问题/交接记录以纯文件存在项目内。机制包括基于 PID 的 master 锁、provider 钩子自动安装、SQLite 文档与代码搜索索引、按任务/agent/模型/provider 的 token 与成本统计，以及本地 Dashboard（REST API）。通过 git clone + 安装器或 pipx 部署到目标项目，安装时会列出并确认将修改的 hook 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- master 会话锁（PID+启动时间+单调 token）防止过期会话写入
- 任务与问题账本（T<n>/Q<n>）与交接文件跨会话/上下文重置存活
- SQLite 文档/代码搜索索引替代整文件读取
- 按任务、agent、模型与 provider 统计 token、时间与估算成本

## 适用场景

- 让 Claude Code、Codex 等多个 agent 在同一仓库分工且互不重复改代码
- 长任务跨会话/上下文压缩后继续推进并保留决策记录
- 用 Dashboard 追踪各 agent 的 token 消耗与成本

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Session Master Kit coordinates multiple AI coding sessions on one repository.**
> L15: The kit keeps tasks, questions, messages, handover notes, and token usage in plain files next to your code. One ses
> L41: - **Search.** Agents query the SQLite indexes with `doc-search.py` and `code-search.py`.

## 星数曲线

```mermaid
xychart-beta
    title "lsliwko/session-master-kit 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 8 --> 20
    line [9, 12, 13, 14, 15, 18, 19, 19]
```

2026-12-14 9 → 2027-01-02 19（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6963ef94dc54` · [字段定义](../../DATASET.md)*
