# aunysillyme/model-orchestrator

⭐ 71 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/aunysillyme/model-orchestrator) · [官网](https://model-orchestrator.aunysillyme.dev) · 个人维护

**为 AI 编码代理安装模型路由规则，把常规任务分给更便宜模型**

一个以 npm/npx 分发的安装器：在项目中写入路由规则、8 个子代理、hooks 与一个 CLI runner，让用户已有的编码代理按任务类型（批量工作、阅读、规划、审查、验证）选择不同强度与成本的模型。它位于请求层之上，由代理读取规则自行选择通道；与请求级代理/网关可组合使用。支持 Claude Code、Codex、Antigravity CLI、Grok、Hermes 等宿主，安装有交互确认、备份、--dry-run 预览与卸载保留备份等机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 安装路由规则、8 个子代理与 hooks，按任务分派不同模型层级
- lane runner 记录每次运行所用模型/effort，支持验证命令失败退出（exit 24）与配额后切换通道
- 交互式安装器自动检测已有 AI 工具，写入前有确认、时间戳备份与 --dry-run 预览
- 本地路由指标统计；MANIFEST.json 存储模型分配供 aunx route 读取

## 适用场景

- 让编码代理把机械性批量任务交给低成本模型，难题留给强推理模型
- 多个 AI CLI 并存时统一任务委派与结果核验流程
- 某模型达到配额时自动切换到另一计费池的可用通道

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Model router for AI coding agents: routes routine work to cheaper models with routing rules, 8 subagents, hooks an
> L100: An HTTP proxy or gateway such as LiteLLM, Portkey, OpenRouter or claude-code-router swaps the model per request un
> L119: The installer detects your AI tools, shows the proposed setup and asks **Write these files?** with `[Y/n/e]`. Conf

## 星数曲线

```mermaid
xychart-beta
    title "aunysillyme/model-orchestrator 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 15 --> 76
    line [20, 21, 22, 23, 26, 32, 36, 39, 47, 52, 56, 60, 67, 68, 69, 71, 71]
```

2026-11-26 20 → 2026-12-25 71（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5f8f2487077c` · [字段定义](../../DATASET.md)*
