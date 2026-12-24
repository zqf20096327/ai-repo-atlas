# QWED-AI/qwed-verification

⭐ 83 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/QWED-AI/qwed-verification) · [官网](https://docs.qwedai.tech) · 组织维护

**面向 LLM 与 AI Agent 输出的确定性验证层：核验数学、逻辑、SQL、代码与工具调用**

以 Python 库、CLI、自托管 API 与 Docker 镜像形式运行的验证层，用 SymPy、Z3、SQLGlot、Python AST 等确定性引擎检查 LLM 生成内容的正确性与安全性，每个 VERIFIED 结果附带 SHA-256 证据承诺，并区分 status 与 admission 两个独立判定，无法验证即拒绝放行。它不检查意图，不覆盖所有领域，自然语言检查依赖所配置模型做形式化翻译且不验证该翻译。面向需要对 LLM/Agent 输出做运行前把关的开发者，支持 TypeScript/Go/Rust SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性引擎（SymPy/Z3/SQLGlot/Python AST）检查数学、逻辑、SQL 与 Python
- status 与 admission 独立判定，设计为 fail closed
- SystemGuard/MCPPoisonGuard 在 Agent 执行前检查工具调用与 MCP 工具定义
- 提供 Verification Context v1.0/v1.1 签名记录格式与 TypeScript/Go/Rust SDK

## 适用场景

- 在执行前检查 text-to-SQL 生成的 SQL 是否有破坏性语句或注入模式
- 在运行前把关 LLM 生成的 Python 只使用白名单标准库模块
- 在 Agent 调用 shell 命令或文件路径前做策略检查
- 扫描 MCP 工具定义中的注入模式与越界 URL

## 场景标签

 · 领域:LLM 基础设施/输出验证与安全

## 证据(README 行号)

> L14: QWED is an open-source (Apache-2.0) verification layer that checks claims in LLM and AI-agent output with determini
> L45: - **Natural-language checks use an LLM to translate.** `/verify/natural_language` and `/verify/logic` ask the model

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `941353483cac` · [字段定义](../../DATASET.md)*
