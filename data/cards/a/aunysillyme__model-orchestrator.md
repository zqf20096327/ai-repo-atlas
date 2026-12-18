# aunysillyme/model-orchestrator

⭐ 67 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/aunysillyme/model-orchestrator) · [官网](https://model-orchestrator.aunysillyme.dev) · 个人维护

**为 AI 编码 agent 做模型分层的路由安装器：日常任务走便宜模型**

以 npm 包与 CLI（aunx）形式交付的安装器，向项目写入路由规则、8 个子代理、hooks 与 lane runner，使编码 agent 按任务类别（批量工作、阅读、审查、验证、规划、构建）把例行工作分配给更便宜的模型、规划类工作分配给更强的模型。运行在请求层之上，可与 LiteLLM、OpenRouter 等请求级代理组合使用。提供确定性路由建议、验收检查、配额后的 lane 回退与本地路由统计；安装时备份已有文件，健康检查默认不发提示。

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

- 按任务类别的路由规则与确定性建议命令 aunx route
- lane runner 记录每轮模型与 effort，配额后按 fallbacks.json 切换 lane
- 验收检查命令失败时以退出码 24 标记失败并保留输出
- 交互式安装器检测已有 AI 工具并合并 hooks，备份目录被 gitignore

## 适用场景

- 让编码 agent 把批量重复任务交给便宜模型以分层使用已订阅的 AI 工具
- 多个 AI CLI 并存时按能力、计费与选择顺序分配规划/审查/验证角色
- 为本地或私有数据任务指定本地运行时 lane

## 场景标签

`模型网关` `多智能体` `编码 Agent` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Model router for AI coding agents: routes routine work to cheaper models with routing rules, 8 subagents, hooks an
> L28: The package sits **above the request layer**: your agent reads the rules and picks the lane. Request-level proxies 

## 星数曲线

```mermaid
xychart-beta
    title "aunysillyme/model-orchestrator 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-28", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 15 --> 71
    line [19, 20, 21, 22, 23, 26, 32, 36, 39, 47, 52, 56, 60, 67]
```

2026-11-19 19 → 2026-12-18 67（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bc7895cd27b3` · [字段定义](../../DATASET.md)*
