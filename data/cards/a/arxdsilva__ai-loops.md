# arxdsilva/ai-loops

⭐ 4 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/arxdsilva/ai-loops) · 个人维护

**面向开发者的多智能体编码工作流插件：工单进 PR 出**

loops 是安装在 Claude Code、GitHub Copilot、Codex、Cursor、Gemini CLI 等编码代理上的多智能体工作流插件，支持 10 种代理工具。接收 GitHub/GitLab/Jira/Linear 工单或纯文本后，依次执行 research、plan、build、verify、prove、reflect 六阶段：规划由第二个代理审查，多工程师并行构建，独立 QA 代理复测每条声明，产品审查者手工验证每条验收标准后附证据开 PR。带强制门禁：新代码测试覆盖率≥70%、race detector 下跑测试、安全扫描，所有决策与工具调用记录进 events.jsonl 与离线 HTML 报告。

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

- 工单进 PR 出：七阶段流程各设代码强制门禁
- 独立 QA 代理复测每条声明，验收标准附手工证明
- backlog 模式多 lane 并行处理整个 issue 列表，支持 token/agent 预算上限
- 支持 15 种后端语言，零运行时依赖，首用下载校验过的单个二进制

## 适用场景

- 把 GitHub/Jira 工单直接交给代理团队完成并开 PR
- 批量清理积压 issue 列表（backlog 多 lane 并行）
- 对 AI 生成代码要求可验证证据与覆盖率门禁的团队

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L7: **loops** is an open-source, multi-agent workflow plugin for **Claude Code, GitHub Copilot, Codex, Cursor, Gemini CL
> L38: That's it. Nothing else to install: the plugin downloads one checksummed `loops` binary on first use. You need `gh`
> L62: 4. **Verify.** A separate QA agent per engineer re-runs every claim and sends failures back with a reproduction. Th

## 星数曲线

```mermaid
xychart-beta
    title "arxdsilva/ai-loops 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-19", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-06 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ef36555def4a` · [字段定义](../../DATASET.md)*
