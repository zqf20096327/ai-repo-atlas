# LittleChenLiya/teamlead

⭐ 72 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/LittleChenLiya/teamlead) · [官网](https://www.npmjs.com/package/@xiangyixie/teamlead) · 个人维护 · 中文 README

**为 coding agent 配的调度领班：一句目标拆并行任务线并汇总**

同一引擎提供 teamlead CLI、MCP 工具与 DeepSeek Harness 插件三种形态：读取工作目录后把目标拆成可并行的子任务，调用本机已登录的 agent 命令（默认 claude，可选 codex/opencode 或自定义命令）执行，进度与产物落盘到 ~/.teamlead/state，进程被杀后可 resume 续跑，结束按工作目录校验产物并合并报告。经 npx 一条命令可接入 Codex/Claude Code 并写入自动调度规则；子 agent 仅支持一层委派，token 用量只能从 claude 与 opencode 的输出读到。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 目标拆解为并行子任务，默认最多四条同时跑
- 状态落盘支持断点续跑（status/resume/report/cancel/list）
- CLI、MCP 六工具与 Claude Code 插件三种接入形态
- 产物按工作目录校验，找不到即报错

## 适用场景

- 把一个目标拆给多个 coding agent 会话并行完成
- 宿主重启后从原计划恢复未完成的任务线
- 给 Codex/Claude Code 配置保守的自动派活规则

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: 给 Codex、Claude Code 等 coding agent 配一个团队领班：一句目标，拆成并行任务线，跑完验收产物、断点续跑，最后合并成一份报告。
> L7: 同一个引擎提供 `teamlead` 命令行、MCP 工具和 DeepSeek Harness 插件。你的 agent 负责理解和调用，teamlead 负责调度、执行和留下可恢复的运行记录。
> L43: 2. 用你机器上已经装好、已经登录的 agent 命令跑子任务（默认 `claude`，也可以 `--backend codex` 或 `--backend opencode`）。

## 星数曲线

```mermaid
xychart-beta
    title "LittleChenLiya/teamlead 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 67 --> 73
    line [68, 70, 72, 71, 72, 72]
```

2026-12-05 68 → 2026-12-16 72（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1e7c880205c8` · [字段定义](../../DATASET.md)*
