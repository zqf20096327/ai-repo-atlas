# FlorianBruniaux/ctxharness

⭐ 32 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/FlorianBruniaux/ctxharness) · [官网](https://ctxharness.bruniaux.com/) · 个人维护

**为开发者检测 AI 指令文件漂移并审计 agent 配置的 CLI**

本地 CLI 与 TypeScript 库，读取 CLAUDE.md、AGENTS.md、.cursorrules 等文件，将其中声明的路径、npm 脚本、版本等事实与代码库比对，输出漂移发现与可移植 JSON 报告；并提供 Claude Code 与 Codex 配置诊断（含 MCP 声明检查）与 CI 断言集成。全部检查为本地确定性规则，无需 LLM API key；报告仅证明声明存在，不证明客户端加载或执行。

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

- 本地确定性检查，无需 LLM 与 API key
- 读取 CLAUDE.md/AGENTS.md/.cursorrules 并比对本地代码事实
- Claude Code 与 Codex 配置诊断（含 MCP 声明与期望契约）
- 输出去除路径与凭据的可移植 JSON，可在 CI 中验证

## 适用场景

- CI 中拦截指向已删除文件或脚本的过时 AI 文档
- 按团队契约要求或禁止特定 MCP 配置项
- 从共享源为 Claude Code/Cursor/Codex 生成指令前检查一致性

## 场景标签

 · 领域:开发者工具/AI 工作流质量保障

## 证据(README 行号)

> L8: **Deterministic checks for coding agent instructions and configuration. No LLM required.**
> L18: CTX Harness is a local CLI and TypeScript library. It reads your existing `CLAUDE.md`, `AGENTS.md` and `.cursorrule
> L39: Use CTX Harness for context engineering checks on AI documentation and agent configuration, including Claude Code, 

## 星数曲线

```mermaid
xychart-beta
    title "FlorianBruniaux/ctxharness 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-08"]
    y-axis "stars" 25 --> 33
    line [26, 27, 28, 29, 30, 31, 32, 32]
```

2026-11-08 26 → 2026-12-08 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6c56ffac95d5` · [字段定义](../../DATASET.md)*
