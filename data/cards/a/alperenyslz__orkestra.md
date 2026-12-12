# alperenyslz/orkestra

⭐ 6 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/alperenyslz/orkestra) · 个人维护 · 中文 README

**编排多个编码 CLI 与模型端点协作完成开发任务的指挥框架**

以 Claude Code、Codex CLI 或 Gemini CLI 作为 conductor 主机，将编码任务拆解为可审批的计划，分派给 Codex、Antigravity、DeepSeek 等工具端点；各工具在独立 Git worktree 中工作，由 conductor 验证集成结果，并可路由到不同模型家族做审查。提供审批记录、推送默认关闭、第三方策略与用量/成本限制等安全与成本控制机制。通过 shell 安装器或 Git clone 安装，仅支持 macOS 和 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- conductor 规划-审批-分派流程，工具在独立 Git worktree 中工作
- 审查可路由到不同模型家族
- 可注册 OpenAI-compatible 或 Anthropic-compatible 端点作为 instrument
- 成本分级与付费 API 预算、订阅用量阈值策略

## 适用场景

- 将一个编码任务拆分给多个模型 CLI 并行完成
- 在合并前由不同模型家族做代码审查
- 控制多模型调用的成本与用量

## 场景标签

`多智能体` `代码审查` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: Give a coding task to Claude Code, Codex CLI, or Gemini CLI. That session acts as the conductor. It breaks the task
> L63: Run `ork-setup instrument add` for an OpenAI-compatible or Anthropic-compatible endpoint. For a CLI or a Claude Cod

## 星数曲线

```mermaid
xychart-beta
    title "alperenyslz/orkestra 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-09 5 → 2026-12-12 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `fe6232f08c4d` · [字段定义](../../DATASET.md)*
