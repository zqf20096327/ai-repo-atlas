# MikeGT4/agent-tree

⭐ 34 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/MikeGT4/agent-tree) · [官网](https://www.digitalroots.de/en/leistungen/software/agent-tree/) · 个人维护

**Claude Code 的终端侧边栏：跨终端实时呈现代理树并管理会话**

以 Claude Code 插件形式安装的终端侧边栏：将各终端会话中的代理渲染为实时树状视图（最多同时显示 64 个代理），支持停止/重定向子代理、切换主会话与新子代理的模型与 effort 级别、一键压缩上下文，并提供报告、文件、日志、成本与终端五个标签页。还维护提示缓存到期倒计时，提示在缓存过期前发送消息或压缩以节省 token。依赖 Claude Code 2.1.326+；可选配置将简单任务交给本地模型执行。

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

- 跨所有打开终端的实时代理树视图（最多 64 个）
- 提示缓存到期倒计时与一键压缩上下文
- 子代理的停止、重定向与模型/effort 切换
- 可选将简单任务交给本地模型（Ollama、LM Studio）

## 适用场景

- 并行运行多个 Claude Code 子代理时统一查看和管控
- 订阅套餐下利用提示缓存窗口安排回话时机
- 关注 token 成本与上下文余量的日常编码工作流
- 把简单子任务分流到本地模型以节省配额

## 场景标签

`编码 Agent` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L3:  A side pane for Claude Code that shows a session's agents as a live tree.
> L26: Stop and correct running sub-agents, switch model and effort for them and the main session, change the look, watch 
> L36: Optional: Claude Code hands simple tasks to your local model (Ollama, LM Studio) and saves tokens.

## 星数曲线

```mermaid
xychart-beta
    title "MikeGT4/agent-tree 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-23"]
    y-axis "stars" 23 --> 35
    line [24, 25, 27, 28, 29, 31, 33, 34, 34]
```

2026-11-25 24 → 2026-12-23 34（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a8988529e820` · [字段定义](../../DATASET.md)*
