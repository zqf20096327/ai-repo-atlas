# sawrus/agent-guides

⭐ 21 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/sawrus/agent-guides) · [官网](https://sawrus.github.io/agent-guides) · 个人维护

**给多 coding agent 团队统一验收门禁与共享规则集**

面向同时使用多个编码 agent 的团队：为 Claude Code、Codex、OpenCode 提供统一的"done"定义——agent 停止时运行 make test/lint、检查 CHANGELOG 并把结果记录到 .agentic/gate/last.json；guardrails 在 prod 上下文拦截 kubectl/helm 等风险命令、写 SQL、.env 访问、force push 与递归删除；附带 64 条规则覆盖 16 个专业方向，按各 agent 原生格式安装，公司规则可覆盖内置规则；提供 GitHub Action/GitLab CI 模板与团队报告。通过 npx 安装器或 Claude Code 插件市场安装。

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

- 统一的"done"门禁：运行测试/lint 并记录验收结果到 .agentic/gate/last.json
- Guardrails 拦截风险命令（prod 上下文 kubectl/helm/oc、写 SQL、.env 与私钥访问、force push）
- 64 条规则、16 个专业方向，按各 agent 原生格式安装，公司规则优先级高于内置规则
- GitHub Action / GitLab CI 模板与 agentic report/bench 团队度量

## 适用场景

- 让团队内多个编码 agent 遵守同一套完成标准
- 在 CI 中对每个 PR/MR 运行统一验收门禁
- 限制 agent 在生产环境执行危险命令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: # agentic — a quality gate and guardrails for teams that use several coding agents
> L3: > One definition of "done" for Claude Code, Codex and OpenCode. A gate runs your checks and records acceptance. Guar
> L29: - **One shared rule set.** 64 rules for 16 specializations (8 software, 8 DevOps), installed in the native format

## 星数曲线

```mermaid
xychart-beta
    title "sawrus/agent-guides 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-23"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-24 20 → 2026-12-23 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a6d4e05d5554` · [字段定义](../../DATASET.md)*
