# anmoln7/agent-standard-oss

⭐ 19 · Shell · MIT · 推送 2026-12-27 · [GitHub](https://github.com/anmoln7/agent-standard-oss) · [官网](https://anmoln7.github.io/agent-standard-oss/) · 个人维护

**给 AI 编码 agent 的指令文件维护规范与配套脚本**

一套约定加无依赖 bash 工具，用于保持 AGENTS.md/CLAUDE.md 等指令文件单一来源且不漂移：AGENTS.md 作为唯一真源、CLAUDE.md 以一行 include 指向，配合路径级作用域规则、docs/solutions/ 修复日志、Keep in sync 同步块与 SessionStart 自愈钩子。工具层含 adopt 向导、只读检查（--check 输出 L0–L3 成熟度与 STD 检查 ID）、密钥扫描/审计、提交身份与多账号部署规范，并提供 GitHub Action 在 CI 中执行检查。面向使用 AI 编码 agent 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AGENTS.md 单一真源 + CLAUDE.md 一行 include，跨 Claude Code/Codex/Cursor/Gemini 通用
- adopt --check 输出 L0–L3 成熟度评分与 STD-01…STD-06 检查 ID，可接入 CI
- pre-commit 密钥扫描与全历史密钥审计（bin/secrets-audit）
- 模型路由策略（§8）：按配额与质量在多模型间分配任务

## 适用场景

- 仓库里 AGENTS.md 与 README 内容不同步导致 agent 执行过时规则
- 团队想在 CI 中强制检查指令文件是否符合规范
- 多账号/多模型环境下约束提交身份与部署目标

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L25: agent-standard is a small, opinionated convention for structuring the instruction
> L68: agent-standard is **cross-harness** — a *harness* is whichever tool runs your agent
> L82: |**Instruction drift control**|`AGENTS.md` + `CLAUDE.md` include, `docs/solutions/` fix log, `## Keep in sync` bloc

## 星数曲线

```mermaid
xychart-beta
    title "anmoln7/agent-standard-oss 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-28 19 → 2026-12-27 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `17227ae5b01f` · [字段定义](../../DATASET.md)*
