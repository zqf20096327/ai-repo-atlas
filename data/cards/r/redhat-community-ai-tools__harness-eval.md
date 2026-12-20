# redhat-community-ai-tools/harness-eval

⭐ 38 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/redhat-community-ai-tools/harness-eval) · 组织维护

**给 AI 编码代理配置文件做检查的静态分析工具**

harness-eval 读取引导 AI 编码代理的文件（CLAUDE.md、AGENTS.md、skills、hooks、settings、MCP 配置等），对 Claude Code、Cursor、Copilot、Gemini CLI 等多种代理的配置自动定位并运行 101 条确定性规则，输出 lint 报告、安全审计风险评级（SAFE/CAUTION/UNSAFE）与 CI 门禁。不调用 LLM、不联网、结果可复现。提供 pip 包、GitHub Action、Tekton Task、pre-commit hook、Claude Code 插件与 Cursor 命令等集成方式。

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

- 101 条确定性规则，无 LLM、无网络、结果可复现
- harness-security 输出 SAFE/CAUTION/UNSAFE 风险评级
- harness-gate 以退出码适配 CI 门禁流程
- 支持 GitHub Action、Tekton、pre-commit 等多种集成

## 适用场景

- 在代理运行前检查我的 agent 配置是否损坏或有风险
- 安装第三方 skill 前做安全审计
- 在 CI 中拦截含缺陷的 agent 配置变更

## 场景标签

 · 领域:开发者工具/AI 代理配置检查

## 证据(README 行号)

> L9: harness-eval checks the files that steer an AI coding agent: instruction
> L14: It works with Claude Code, Cursor, Copilot, Gemini CLI, Codex, OpenCode,
> L16: 101 deterministic rules against them. No LLM, no network, the same answer on

## 星数曲线

```mermaid
xychart-beta
    title "redhat-community-ai-tools/harness-eval 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-02", "2026-12-03", "2026-12-20"]
    y-axis "stars" 34 --> 39
    line [35, 36, 37, 38, 38]
```

2026-11-21 35 → 2026-12-20 38（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `592b9bcba69c` · [字段定义](../../DATASET.md)*
