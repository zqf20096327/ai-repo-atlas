# junbo-hh/hermes-codemode

⭐ 5 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/junbo-hh/hermes-codemode) · 个人维护 · 中文 README

**Hermes Agent 插件：让模型写 JS 在沙箱里编排工具调用**

面向 Hermes Agent 的插件，实现 code-as-orchestration：模型生成 JavaScript 片段，在 QuickJS 沙箱（独立子进程、256 MB 内存上限、超时硬杀、无网络无文件系统）中循环调用 MCP 工具与内置工具，中间结果不进入上下文窗口，仅返回最终答案与统计。工具目录用 BM25 按需检索 schema，附带超时、工具调用数与结果体积预算。适用于多工具调用且单次结果大的任务；README 附带对比实验数据与复现脚本。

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

- 模型写 JS 调用工具，中间数据不进上下文窗口
- QuickJS 沙箱：独立子进程、内存上限、超时硬杀、无网络/文件访问
- BM25 按需检索工具 schema，拼写纠正与可捕获错误提示
- 每次运行的超时、工具调用数与结果体积预算

## 适用场景

- 抓取多个页面并聚合筛选后再回答，减少 token 消耗
- 让 Agent 在一次推理内完成搜索+提取+汇总的多步工具链
- 对 MCP 工具统一走沙箱编排并保留 Hermes 的审批与凭据管理

## 场景标签

`Agent 框架` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L1: # codemode — Code-as-Orchestration for Hermes Agent
> L45: |**Tool bridge**|Every MCP tool (`mcp__*`) plus an allowlist of built-ins (`web_search`, `web_extract` by default) 
> L58: hermes plugins install junbo-hh/hermes-codemode --enable

## 星数曲线

```mermaid
xychart-beta
    title "junbo-hh/hermes-codemode 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-17", "2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-03 3 → 2026-12-26 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `595b488647aa` · [字段定义](../../DATASET.md)*
