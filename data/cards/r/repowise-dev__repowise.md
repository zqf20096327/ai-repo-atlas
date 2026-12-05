# repowise-dev/repowise

⭐ 8,504 · Python · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/repowise-dev/repowise) · [官网](https://repowise.dev) · 组织维护 · 中文 README

**为开发者与编码 agent 提供本地代码库索引与分析的 MCP 工具**

Repowise 在本地对代码、git 历史、测试与决策建立一次索引，通过十个任务型 MCP 工具供 Claude Code、Codex、Cursor 等 agent 查询，替代逐文件 grep；同时提供浏览器仪表盘展示调用图、架构图、健康评分、变更影响、死代码与决策记录。核心分析（图、风险、健康、死代码）不调用 LLM、索引无需 API key，本地语义搜索可用 Ollama 嵌入模型。安装需 Python 3.11+、Git，仪表盘需 Node 20+。另有 repowise.dev 托管版与 PR bot。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十个任务型 MCP 工具，覆盖 30 种语言的调用图与架构图
- 1-10 分文件健康评分（59 个确定性检测器），基于 bug 历史验证
- 符号级变更影响分析、测试选择与跨仓库 API 契约守卫
- repowise distill 压缩命令输出并保留错误行

## 适用场景

- 让编码 agent 查询本地索引而不用重复读文件
- 评估 PR 风险与改动影响范围
- 生成并维护模块 wiki 与文档漂移检查
- 按修复优先级队列治理代码债务

## 场景标签

`编码 Agent` `语义搜索` · 领域:编码与开发

## 证据(README 行号)

> L8: Your coding agent asks the index instead of grepping and opening files, so it does about half the work.
> L21: 30 languages · Claude Code, Codex, Cursor and any MCP host · free and open source
> L48: uv tool install repowise          # needs Python 3.11+ and Git. Or: pipx install repowise

## 星数曲线

```mermaid
xychart-beta
    title "repowise-dev/repowise 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 7832 --> 8565
    line [8086, 7893, 8097, 8105, 8116, 8127, 8132, 8141, 8150, 8156, 8170, 8179, 8178, 8186, 8194, 8201, 8231, 8271, 8322, 8344, 8352, 8366, 8406, 8433, 8460, 8504]
```

2026-11-02 8,086 → 2026-12-05 8,504（+418）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `8e9a4d8bfd58` · [字段定义](../../DATASET.md)*
