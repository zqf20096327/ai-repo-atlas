# LittleChenLiya/teamlead

⭐ 68 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/LittleChenLiya/teamlead) · [官网](https://www.npmjs.com/package/@xiangyixie/teamlead) · 个人维护 · 中文 README

**给开发者的多 agent 任务编排器：一句目标拆并行任务线并汇总**

提供三种入口的编排引擎：独立 CLI、Claude Code/Cursor 的 MCP 工具、DeepSeek Harness 插件，共用同一套实现。输入一句话目标后，它读取工作目录拆解为可并行子任务（默认最多四条同时跑），调用本机已登录的 agent 命令（默认 claude，可选 codex/opencode，或经 --agent-command 接入 Gemini CLI、Qwen Code、aider 等 stdin/stdout 兼容命令）执行，进度与产物落盘至 ~/.teamlead/state，进程被杀后可 resume 续跑，结束后按工作目录校验产物并输出合并报告。限制：子任务只支持一层委派，图形界面类 agent 无命令行入口无法接入。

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

- 一句目标拆成并行任务线，默认最多四条同时跑，最后合并成报告
- 状态落盘 ~/.teamlead/state，宿主重启或进程被杀后可 resume 接着跑
- 复用已装 agent 命令的登录状态，不存储 key；可用 --agent-command 接入任意 stdin/stdout 兼容命令
- 通过 MCP 暴露六个工具（run/status/resume/list/report/cancel），可挂进 Claude Code 或 Cursor

## 适用场景

- 把多文件改写、反馈归类加发布说明这类活拆给多个子 agent 并行跑
- 长任务中途关机，第二天用 resume 从记录的计划继续
- 在 Claude Code 或 Cursor 对话里直接派活并查进度
- 给子 agent 单独换网关路由（--agent-env）而不动全局配置

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: 装不装宿主都能用：独立命令行、Claude Code / Cursor 的 MCP 工具、DeepSeek Harness 插件，三种入口共用同一套引擎。
> L34: 2. 用你机器上已经装好、已经登录的 agent 命令跑子任务（默认 `claude`，也可以 `--backend codex` 或 `--backend opencode`）。

## 星数曲线

```mermaid
xychart-beta
    title "LittleChenLiya/teamlead 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 67 --> 69
    line [68, 68]
```

2026-12-05 68 → 2026-12-06 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `12950c76b2ef` · [字段定义](../../DATASET.md)*
