# tim-mccrimmon/structured-context-spec

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/tim-mccrimmon/structured-context-spec) · [官网](https://structuredcontext.dev) · 个人维护

**为 AI 系统构建、校验与版本化结构化上下文的开放规范**

SCS 是一份开放规范及其配套 CLI 校验器：将 AI 系统使用的上下文（规则、禁止项、给定事实）组织为 YAML 格式的 SCD 文档，按 Domain 与 Project 两级打包，经命名审批人版本化后通过 `scs compile` 编译为确定性制品，可渲染为 CLAUDE.md、AGENTS.md、系统提示等运行时形态。提供 sdlc/cdmo/mca 三个行业本体起点，附四个示例仓库。通过 GitHub Release 以 wheel 分发，不发布在 PyPI；Agent Skills 与可选 MCP 服务器支持 AI 助手代为构建与版本化。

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

- Domain/Project 两级上下文打包，独立编译、命名审批人版本化
- 三种 SCD 形式：prohibitions/directives/facts，引用标准以 `std:` 形式表达
- Policy SCD 可编译为 Cedar `forbid` 策略，digest 使用 RFC 8785 规范化 JSON
- Agent Skills 与可选 MCP 服务器支持助手参与完整生命周期

## 适用场景

- 受监管组织为 AI 工具留存可审计的上下文审批记录
- 将分散在各工具中的指令文件、规则文件夹收敛为统一版本化来源
- 让 AI 助手按规范协助构建并版本化团队上下文仓库

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L25: SCS gives that context the discipline of code. It is structured, validated, versioned, and
> L53: approver. `scs compile` turns it into one compact, deterministic artifact that names its
> L62: # Python 3.11 or later, and git; installs scs and scs-validate from the GitHub release

## 星数曲线

```mermaid
xychart-beta
    title "tim-mccrimmon/structured-context-spec 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `1fc34a218d10` · [字段定义](../../DATASET.md)*
