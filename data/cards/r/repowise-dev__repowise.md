# repowise-dev/repowise

⭐ 8,572 · Python · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/repowise-dev/repowise) · [官网](https://repowise.dev) · 组织维护

**为 AI 编码代理索引代码库，提供健康分与 MCP 工具**

在本地索引仓库的代码、git 历史、测试与决策记录，通过 MCP 向 Claude Code、Codex、Cursor 等 agent 提供 10 个任务型工具（调用图、变更风险、测试定位、健康评分等），并生成模块 wiki、死代码清单与重构计划；索引与图/健康分析不调用 LLM、无需 API key，语义搜索可选接 Ollama 嵌入。经 uv/pipx 安装，提供本地 dashboard（需 Node 20+），另有托管版 repowise.dev 与 PR bot（约 15 美分/PR）。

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

- 10 个任务型 MCP 工具，一次调用返回调用者、风险、测试与归属
- 31 语言的调用图与架构图、C4 视图，索引阶段零 LLM 调用
- 59 个确定性检测器给出 1-10 文件健康分，并与 bug 历史自校验
- distill 命令裁剪测试/git 输出，expand 可完整还原

## 适用场景

- 让编码 agent 不再反复 grep 代码库，降低 token 消耗
- 改动前查看符号级影响范围与应运行的测试
- 为模块自动生成 wiki 并检测文档漂移
- 获取修复优先级队列与七类重构计划交给 agent 执行

## 场景标签

 · 领域:开发者工具/代码智能

## 证据(README 行号)

> L7:  Repowise indexes your code, git history, tests and decisions once, on your machine.
> L21: 31 languages · Claude Code, Codex, Cursor and any MCP host · free and open source
> L84: - Your agent gets **ten task-shaped MCP tools**. Ask about several files at once

## 星数曲线

```mermaid
xychart-beta
    title "repowise-dev/repowise 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 8083 --> 8616
    line [8127, 8132, 8141, 8150, 8156, 8170, 8179, 8178, 8186, 8194, 8201, 8231, 8271, 8322, 8344, 8352, 8366, 8406, 8433, 8460, 8504, 8523, 8536, 8551, 8572, 8572]
```

2026-11-12 8,127 → 2026-12-11 8,572（+445）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `3851b8fbd355` · [字段定义](../../DATASET.md)*
