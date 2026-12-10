# nickhuuu/PyHarness-Code-Studio

⭐ 3 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/nickhuuu/PyHarness-Code-Studio) · [官网](https://nickhuuu.github.io/PyHarness-Code-Studio/) · 个人维护 · 中文 README

**本地 Coding Agent 工作台：流式对话、Diff 审批与 Git 回滚**

基于 Vue 3 + FastAPI + Pydantic AI 的本地编程工作台：用户在统一界面跟踪 Agent 的流式思考输出、审批文件 Diff 与 Shell 命令或切换全自动模式。提供多工作区切换、全局与工作区级多文件 Skills（SKILL.md/scripts/references）、Markdown 定义的 Subagent 委派，任务前后用 Git 快照与 diff 复查改动，回滚时保留原有未提交修改。需自备 DeepSeek API Key，前后端分别以 pnpm 与 uvicorn 启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 审批机制用 DeferredToolRequests 跨 HTTP 请求暂停/恢复 Agent 执行
- 多文件 Skills 双栏编辑器，工作区同名 Skill 优先于全局
- Subagent 支持提示词/读写权限配置与嵌套执行轨迹查看
- 任务前 Git 快照保护，回滚 Agent 改动时保留未提交修改

## 适用场景

- 本地让 Agent 修改代码时逐个审批 Diff 和 Shell 命令
- 为不同项目维护各自的工作区 Skills 与 Subagent 配置
- 任务结束后逐文件复查改动并按需回滚

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  ORION Coder 是一款本地 AI 编程工作台，支持切换工作区、管理全局与工作区的多文件 Skills、配置并委派 Subagent，让你通过思考强度可调的流式对话跟踪执行，按需审批文件 Diff 和 Shell 命令或切换
> L107:     UI["Vue 3 · TypeScript · Vite"] <-->|"SSE 事件 / REST"| API["FastAPI"]
> L112: - **流式执行与审批恢复**。`run_stream_events()` 把执行事件推送到前端。审批使用 `DeferredToolRequests` / `DeferredToolResults` 跨 HTTP 请求暂停和恢

## 星数曲线

```mermaid
xychart-beta
    title "nickhuuu/PyHarness-Code-Studio 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `661cc2a1c10c` · [字段定义](../../DATASET.md)*
