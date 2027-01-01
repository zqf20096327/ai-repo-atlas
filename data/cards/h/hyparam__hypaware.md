# hyparam/hypaware

⭐ 19 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/hyparam/hypaware) · [官网](https://hypaware.ai) · 组织维护

**为 AI agent 记录会话历史的本地可查询观测工具**

以后台守护进程捕获多种 AI 客户端（Claude Code、Codex、Cursor、OpenCode 等）的会话，存入本地开放表格文件缓存，构成会话、仓库、文件、工具与技能的关联图；支持 SQL/搜索查询、由客户端用自然语言回答历史问题、生成报告与改进建议。可选云同步支持团队跨成员分析。需 Node.js 22.12+，通过 npm 安装；本地模式记录不上传，团队同步需联系维护方开通组织。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台守护进程捕获既有 AI 客户端会话，无需改变工作方式
- 本地存储为开放表格文件并链接成会话-仓库-工具图
- SQL/grep 直接查询，或 hyp ask 让客户端用自然语言回答
- 从历史模式生成带证据会话的具体修复建议与周期报告

## 适用场景

- 排查 agent 反复出现的问题并沉淀为技能修复
- 按任务维度统计团队的 AI 用量、花费与失败模式
- 检索曾经处理过某模块或某错误的历史会话

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: HypAware is the improvement loop for all your agents. It records every
> L5: more) into one queryable history on your machine. Then it helps you find
> L8: - **Collect.** A lightweight background daemon captures sessions from the

## 星数曲线

```mermaid
xychart-beta
    title "hyparam/hypaware 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-17", "2026-12-31", "2027-01-01"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-12-03 17 → 2027-01-01 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3ea00d9ba967` · [字段定义](../../DATASET.md)*
