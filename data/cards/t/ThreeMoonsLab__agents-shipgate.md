# ThreeMoonsLab/agents-shipgate

⭐ 81 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/ThreeMoonsLab/agents-shipgate) · [官网](https://threemoonslab.com/agents-shipgate/) · 组织维护

**AI 代理能力变更的确定性合并门禁 CLI 与 GitHub Action**

开源 CLI 与 GitHub Action，对 AI 生成的代理能力变更做本地化、静态的 Tool-Use Readiness 审查：扫描 MCP、OpenAPI、OpenAI Agents SDK、Anthropic Messages API、Google ADK、LangChain/LangGraph、CrewAI、n8n 等工件，在代理获得生产级权限前输出确定性报告与合并裁决。默认不执行代理、不调用 LLM、不访问网络；无清单时可作咨询性 diff，有清单时可给出 blocked 裁决，并提供防删除门禁的检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 静态审查：无代理执行、无 LLM 调用、无网络访问
- 扫描 MCP/OpenAPI/多框架工具面并输出确定性 Tool-Use Readiness Report
- 带清单时给出合并裁决（blocked），并检测门禁被删除的情形
- 提供 GitHub Action 形式，可在 PR 中发布咨询性评论

## 适用场景

- 在编码代理修改工具配置的 PR 合并前查看具体改了什么
- 为自建工具面的仓库设发布门禁并命名阻塞项
- 在 CI 中以咨询评论形式提示代理能力变更

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L13: **The deterministic merge gate for AI-generated agent capability changes.**
> L17: Agents Shipgate is an open-source CLI and GitHub Action for local-first, static
> L21: deterministic **Tool-Use Readiness Report** before your agent gets

## 星数曲线

```mermaid
xychart-beta
    title "ThreeMoonsLab/agents-shipgate 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 79 --> 88
    line [87, 80, 81, 81]
```

2026-11-27 87 → 2026-12-26 81（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `07a7549e94fc` · [字段定义](../../DATASET.md)*
