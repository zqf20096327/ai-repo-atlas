# ThreeMoonsLab/agents-shipgate

⭐ 87 · Python · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/ThreeMoonsLab/agents-shipgate) · [官网](https://threemoonslab.com/agents-shipgate/) · 组织维护

**AI 生成的 agent 能力变更的确定性合并门禁 CLI 与 GitHub Action**

面向 AI agent 工具面的本地静态审查工具：扫描 MCP、OpenAPI、OpenAI Agents SDK、Google ADK、LangChain/LangGraph、CrewAI、n8n 等工作流与配置工件，比较基线与工作树之间的授权变更（如 Claude Code allow 规则、MCP server 增删），输出确定性 Tool-Use Readiness 报告与合并裁决。默认无 agent 执行、无 LLM 调用、无网络访问；带 manifest 的仓库可输出 blocked 等裁决，静态无法枚举动态构建的工具面时返回 insufficient_evidence 并转人工。提供 CLI 与 GitHub Action，当前版本默认 advisory 模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 静态扫描 MCP/OpenAPI/多框架工具面，无 LLM 调用与网络访问
- 输出确定性合并裁决，退出码与裁决分离为 CI 策略选择
- 门禁移除检测具备抑制免疫，识别 agent 删除 CI 门禁的场景
- 每个结果自带覆盖范围说明，动态工具面返回 insufficient_evidence 转人工

## 适用场景

- PR 修改 .mcp.json 或 .claude/settings.json 时审查授权变化
- 为 agent 仓库的 MCP/OpenAPI 导出加 CI 门禁
- 检测 coding agent 是否在 PR 中削弱了审查门禁

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L13: **The deterministic merge gate for AI-generated agent capability changes.**
> L17: Agents Shipgate is an open-source CLI and GitHub Action for local-first, static
> L21: deterministic **Tool-Use Readiness Report** before your agent gets

## 星数曲线

```mermaid
xychart-beta
    title "ThreeMoonsLab/agents-shipgate 星数(近 5 点)"
    x-axis ["2026-10-26", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-28"]
    y-axis "stars" 86 --> 91
    line [90, 88, 90, 87, 87]
```

2026-10-26 90 → 2026-11-28 87（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `dcc12adf904b` · [字段定义](../../DATASET.md)*
