# repowise-dev/repowise

⭐ 8,536 · Python · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/repowise-dev/repowise) · [官网](https://repowise.dev) · 组织维护 · 中文 README

**本地代码库索引与仪表盘，为开发者及其编码 agent 提供代码情报**

Repowise 在本地对代码、git 历史、测试与架构决策建立索引，提供调用图、健康评分、变更风险、死代码检测、生成的模块 wiki 与决策挖掘，并通过本地仪表盘展示。对编码 agent 侧，它以 MCP 服务器形式提供十个任务型工具，index 阶段不调用 LLM、无需 API key，答案确定性可复现；可选接入 ollama 做本地语义搜索、用模型撰写文档。通过 uv/pipx 安装，需 Python 3.11+、Git，仪表盘需 Node 20+。另提供 repowise.dev 托管版与 PR 审查机器人。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十个任务型 MCP 工具，支持 Claude Code、Codex、Cursor 等任意 MCP host
- 索引与图表零 LLM 调用、无 API key，同一 diff 输出确定性结果
- 30 语言调用图、健康评分（59 个确定性检测器）、死代码与测试智能
- repowise distill 压缩命令输出且可 expand 还原

## 适用场景

- 让编码 agent 查询索引而非反复 grep 代码库
- 合并前评估 diff 的影响范围与应运行的测试
- 定位需要优先修复的文件与可安全删除的死代码
- 从 ADR、注释与提交历史挖掘架构决策

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7:  Repowise indexes your code, git history, tests and decisions once, on your machine.
> L20: Graph, risk, health, tests and dead code make zero LLM calls · no API key to index ·
> L82: - Your agent gets **ten task-shaped MCP tools**. Ask about several files at once

## 星数曲线

```mermaid
xychart-beta
    title "repowise-dev/repowise 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 7829 --> 8600
    line [7893, 8097, 8105, 8116, 8127, 8132, 8141, 8150, 8156, 8170, 8179, 8178, 8186, 8194, 8201, 8231, 8271, 8322, 8344, 8352, 8366, 8406, 8433, 8460, 8504, 8523, 8536]
```

2026-11-07 7,893 → 2026-12-07 8,536（+643）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `cefe2f496dc3` · [字段定义](../../DATASET.md)*
