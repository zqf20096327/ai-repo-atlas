# Green-PT/honey-for-devs

⭐ 374 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Green-PT/honey-for-devs) · [官网](https://github.com/Green-PT/honey-for-devs) · 组织维护

**为 AI 编码代理削减 token 用量与 API 成本的技能+CLI 工具**

由 GreenPT 维护的三件套：一套让编码代理少写代码与文字的技能（lite/full/ultra 三档强度，安全项不压缩）、一个在 Claude Code/Codex/OpenCode 中对命令输出做无损缩短的压缩器，以及一个 CLI（honey doctor 分析每条请求的成本构成、honey-usage 报告实际花费与 CO₂e、honey launch 通过本地代理在 GreenPT 模型上运行 Claude Code/Codex）。README 附带 23 任务与 21 Exercism 任务的基准数据，标注了单次调用与真实代理回路的成本差异限制。安装走 Claude Code 插件市场或 npm 全局安装，MIT 许可。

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

- 技能：少写代码/少写文字/紧凑 agent-to-agent 交接（compact JSON/ESON）
- 输出压缩器在 Claude Code/Codex/OpenCode 中自动缩短命令输出
- honey doctor 列出每条请求携带的系统提示、工具定义、MCP 服务器及成本
- honey launch 以本地代理方式在 GreenPT 模型上运行 Claude Code 与 Codex

## 适用场景

- 为使用 Claude Code/Cursor/Copilot 的开发者降低编码代理的 token 开销
- 分析会话成本构成，找出从未被调用的 MCP 服务器
- 让代理之间的交接数据更紧凑而不丢失信息

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Coding agents that write less and read less.** Honey by GreenPT
> L12: |**An output compressor**|Command output is shortened before the model reads it, automatically, in Claude Code, Cod
> L64: Most of a prompt is not tool output. `honey doctor` reads your own Claude Code sessions

## 星数曲线

```mermaid
xychart-beta
    title "Green-PT/honey-for-devs 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-21", "2026-12-23", "2027-01-01"]
    y-axis "stars" 366 --> 375
    line [367, 368, 369, 370, 372, 373, 374, 373, 374, 374]
```

2026-12-03 367 → 2027-01-01 374（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b6a36ffd8db3` · [字段定义](../../DATASET.md)*
