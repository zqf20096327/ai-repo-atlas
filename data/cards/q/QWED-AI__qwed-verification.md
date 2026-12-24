# QWED-AI/qwed-verification

⭐ 83 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/QWED-AI/qwed-verification) · [官网](https://docs.qwedai.tech) · 组织维护

**给 LLM/Agent 输出做确定性验证的校验层，默认拒绝无法证明的声明**

以 Python 库、CLI、自托管 API 与 Docker 镜像形式运行的验证层：用 SymPy、Z3、SQLGlot、Python AST 等确定性引擎检查数学、逻辑声明及 LLM 生成的 SQL 与 Python，策略守卫在 Agent 执行前检查 shell 命令、文件路径与 MCP 工具定义。结果区分 status（VERIFIED/UNVERIFIABLE/BLOCKED）与 admission（是否可执行），设计为 fail closed，VERIFIED 附带 SHA-256 证据承诺。面向需要在自有环境校验 AI 输出的开发者与平台团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SymPy/Z3/SQLGlot/AST 确定性引擎检查数学、逻辑、SQL、Python 声明
- policy guards 在 Agent 执行前检查工具调用与 MCP 工具定义
- status 与 admission 分离，VERIFIED 附 SHA-256 proof_ref
- 提供 TypeScript/Go/Rust SDK 与 Python 库、CLI、API、Docker 多种形态

## 适用场景

- text-to-SQL 场景在执行前拦截破坏性语句与注入模式
- 运行 LLM 生成的 Python 前做白名单校验
- 检查 AI Agent 的 shell/文件操作与 MCP 工具定义
- 对 LLM 回答做可审计的验证记录（Verification Context v1.x）

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L14: QWED is an open-source (Apache-2.0) verification layer that checks claims in LLM and AI-agent output with determini
> L52: - **Checking an AI agent's tool calls and MCP tool definitions.** `SystemGuard` checks a shell command or a file pa

## 星数曲线

```mermaid
xychart-beta
    title "QWED-AI/qwed-verification 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 78 --> 84
    line [79, 80, 81, 82, 83, 83]
```

2026-11-25 79 → 2026-12-24 83（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0d145c67f9e4` · [字段定义](../../DATASET.md)*
