# MikeGT4/agent-tree

⭐ 37 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/MikeGT4/agent-tree) · [官网](https://www.digitalroots.de/en/leistungen/software/agent-tree/) · 个人维护

**给 Claude Code 用的终端侧栏：跨终端树状管理 agent**

以 Claude Code 插件形式安装的终端侧栏，将当前会话及所有打开终端中的 agent 以实时树显示，最多可同时展示 64 个。提供停止/转向运行中的子 agent、切换模型与 effort、单 agent 成本上限、上下文剩余 token 显示与手动 compact、prompt cache 过期倒计时；对完成的 agent 校验文件变更与测试结果，未通过者标 ⚠ 并可一键 Follow up。可选将简单任务交给本地模型（Ollama/LM Studio）以节省 token。依赖 Claude Code 2.1.326+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨终端实时树状展示最多 64 个 agent 的状态
- 校验完成 agent 的文件变更与测试结果，失败可 Follow up
- 卡住的 agent 在第 4 次重试或触及成本上限时先询问用户
- 本地模型探测（127.0.0.1:11434/1234）与 local_model 工具接入

## 适用场景

- 同时跑多个 Claude Code 子 agent 时集中监控与干预
- 核查 agent 声称完成的任务是否真的改了文件、过了测试
- 关注 token/成本消耗并在 cache 过期前及时行动

## 场景标签

`多智能体` `编码 Agent` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L3:  A side pane for Claude Code that shows a session's agents as a live tree.
> L30: Stop and correct running sub-agents, switch model and effort for them and the main session, change the look, watch 
> L46: Optional: Claude Code hands simple tasks to your local model (Ollama, LM Studio) and saves tokens.

## 星数曲线

```mermaid
xychart-beta
    title "MikeGT4/agent-tree 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 24 --> 38
    line [25, 27, 28, 29, 31, 33, 34, 35, 36, 37, 37]
```

2026-12-01 25 → 2026-12-31 37（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8b3f76d2ca14` · [字段定义](../../DATASET.md)*
