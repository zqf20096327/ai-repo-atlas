# aunysillyme/model-orchestrator

⭐ 68 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/aunysillyme/model-orchestrator) · [官网](https://model-orchestrator.aunysillyme.dev) · 个人维护

**为 AI 编码 agent 安装模型路由规则与子代理，降低成本**

一个面向 AI 编码 agent 的模型路由安装器：通过 npx/npm 交互式安装，向 Claude Code、Codex、Antigravity CLI 等宿主写入路由规则、8 个子代理、hooks 与 lane runner，把常规任务路由到低层模型、难任务路由到推理模型。提供任务分类决策树、任务简报、验证命令（失败退出码 24）与配额耗尽后的 fallback 车道切换，并记录本地路由指标。运行于请求层之上，可与 LiteLLM 等请求级代理组合使用；无路由文件可用粘贴指引手动加载。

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

- 路由规则决策树 + 8 个具名子代理，按任务类型分配模型层级
- lane runner 提供退出码、--expect-file/--expect-json 输出契约与配额 fallback
- 支持 Claude Code/Codex/Antigravity/Grok/Hermes/Qwen Code/OpenCode/Ollama 等宿主
- 安装过程含预览（--dry-run）、备份、卸载保留与自动健康检查

## 适用场景

- 把编码 agent 的常规任务交给低成本模型以减少订阅消耗
- 在多个 AI CLI 之间统一配置任务委派与审查流程
- 为既有订阅内的可用模型建立确定性任务分配

## 场景标签

`模型网关` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Model router for AI coding agents: routes routine work to cheaper models with routing rules, 8 subagents, hooks an
> L100: An HTTP proxy or gateway such as LiteLLM, Portkey, OpenRouter or claude-code-router swaps the model per request un
> L119: The installer detects your AI tools, shows the proposed setup and asks **Write these files?** with `[Y/n/e]`. Conf

## 星数曲线

```mermaid
xychart-beta
    title "aunysillyme/model-orchestrator 星数(近 16 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-28", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 15 --> 72
    line [19, 20, 21, 22, 23, 26, 32, 36, 39, 47, 52, 56, 60, 67, 68, 68]
```

2026-11-22 19 → 2026-12-21 68（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `95f98921ed5a` · [字段定义](../../DATASET.md)*
