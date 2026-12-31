# PromptPartner/agentsmith

⭐ 145 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/PromptPartner/agentsmith) · [官网](https://agentsmith.diy) · 组织维护 · 中文 README

**给 AI agent 工作加规则、校验与凭证的开放代理框架**

AgentSmith 是套在 Claude Code、Codex 等 agent 工具之上的规则与校验层：用户以自然语言描述任务，工具将规则注入每次会话，定义各类型工作的"完成"标准，通过 agentsmith verify 以真实命令运行检查并保存结果凭证；错误可经反馈流程转为新规则或新检查，由人工批准。支持三阶段循环（思考/工作/学习）与分级自主权机制。MIT 许可，本地运行无需账号；提供 macOS/Windows/Linux 独立构建，软件工厂模式需源码安装。规则与检查消耗额外 token。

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

- agentsmith verify 运行 .harness/verify.conf 中的检查并生成结果凭证
- 错误经五步反馈流程转为新规则或检查，人工批准每次变更
- 分级自主权：观察→仅报告→小安全动作→限界内独立工作
- 面向数据、文档、研究、营销、运营、设计的多类工作档案

## 适用场景

- 为交给 AI agent 的代码、表格、文档任务定义可验证的完成标准
- 无人值守运行时在"agent 说完成"与"完成"之间加入独立检查器
- 把工作中的错误固化为自动检查，避免重复犯错

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: # AgentSmith — the open-source agent harness for Claude Code, Codex and more
> L107: Yes. Claude Code and Codex are harnesses: they give a model tools, files and a place to work. AgentSmith is the la
> L111: A language model writes text that fits. “All tests pass” is easy to write, also when no test was run. So AgentSmit

## 星数曲线

```mermaid
xychart-beta
    title "PromptPartner/agentsmith 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2026-12-30", "2026-12-31"]
    y-axis "stars" 143 --> 147
    line [144, 145, 146, 145, 145]
```

2026-12-02 144 → 2026-12-31 145（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8e2efc5b7a1e` · [字段定义](../../DATASET.md)*
