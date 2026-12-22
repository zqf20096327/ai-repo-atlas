# Fr3nky88/handy-hank

⭐ 9 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Fr3nky88/handy-hank) · 个人维护

**让前端编码代理规划、本地 LLM 在沙箱中执行任务的工具**

Handy Hank 是一个 Python CLI：编码代理（Claude Code、Codex CLI 等）担任"工头"，用 YAML 写下目标与验收检查，本地 LLM 在沙箱内以 agent 循环执行任务并自行跑检查，通过后向工头报告，工头再记录 pass/fail 结论。任务不限于代码，也覆盖文档、数据分析与媒体处理。依赖 Linux bubblewrap 或 macOS sandbox-exec 的沙箱、支持 tool calling 的 GPU 模型，以及任意 OpenAI 兼容端点（LM Studio、llama.cpp、Ollama、vLLM）。API key 仅经环境变量传递。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 沙箱执行：文件系统默认只读、home 隐藏、Docker 默认封锁
- checks 门禁：检查未全部通过时拒绝 finish，支持 judge 检查
- 分段预算与停滞检测：最多 4 个动态分段，识别重复动作/报错等模式
- 多模型配置：多个 OpenAI 兼容端点，spec 中按 model 字段选择

## 适用场景

- 让本地 GPU 承担编码代理的执行性工作，节省前沿模型 token
- 在沙箱内跑文档、数据分析、媒体处理等非代码任务
- 对长任务分步规划并逐步验收

## 场景标签

`编码 Agent` `数据分析` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L26: Handy Hank lets a frontier coding agent — Claude Code, Codex CLI, Gemini CLI, Cursor, OpenCode and others — act as 
> L32: The foreman writes a spec in YAML — the goal and the checks that prove it is done. `hank run` executes it as an age
> L61: - Linux with bubblewrap (`bwrap`), or macOS (its `sandbox-exec` runs the sandbox; checked in CI only). On Windows, 

## 星数曲线

```mermaid
xychart-beta
    title "Fr3nky88/handy-hank 星数(近 6 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 10
    line [3, 4, 7, 8, 9, 9]
```

2026-12-06 3 → 2026-12-22 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a2820af7ef10` · [字段定义](../../DATASET.md)*
