# Viktorooos/turnout

⭐ 4 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Viktorooos/turnout) · 个人维护

**为 Claude Code 用户将提示路由到合适的位置、模型与投入并统计节省**

以 Claude Code mod 和 OpenCode 插件形式运行的提示路由器：每个提示先做一次小型分类器调用（Haiku），决定其留在当前对话、交给子代理还是新会话，并选定模型与 effort 等级。逐任务统计节省金额并将返工成本计入；分类失败时提示按原样在当前对话运行；数据仅存本地，不发送提示文本。安装为 Claude Code 插件市场命令或 git clone 后运行脚本；OpenCode 适配器标注为实验性。节省数据来自作者单用户一个月，无对照组。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每提示一次 Haiku 分类调用（约 $0.0005，中位 3.2s）
- 按提示决定运行位置（当前对话/子代理/新会话）、模型与 effort
- 逐任务统计节省并将返工计入，基线可选
- 决策与 token 统计仅存本地文件

## 适用场景

- 长对话中把无关任务路由到新会话以保持上下文较小
- 简单任务自动选用更低成本模型与 effort
- 以 Claude Code 为主要工作流的开发者控制 token 开销

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Before the agent starts, it decides where each prompt should run (this chat, a subagent or a new session) and on w
> L19: Every reply in a long chat re-reads the whole context, so a side question there costs more than it should. Opus on 
> L41: **OpenCode** *(experimental: unit-tested, not yet run live; please report what breaks)*

## 星数曲线

```mermaid
xychart-beta
    title "Viktorooos/turnout 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-07"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-02 4 → 2026-12-07 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `b2d09e22aa7c` · [字段定义](../../DATASET.md)*
