# QWED-AI/qwed-verification

⭐ 81 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/QWED-AI/qwed-verification) · [官网](https://docs.qwedai.tech) · 组织维护

**面向 LLM/Agent 开发者的输出确定性验证基础设施**

QWED 是 Apache-2.0 开源验证层，用 SymPy、Z3、SQLGlot、Python AST 等确定性引擎检查 LLM 与 Agent 输出中的声明，覆盖数学、代码、SQL、逻辑、自然语言与 Agent 工具调用/MCP 定义；设计为 fail-closed，无法验证的声明不报告为已验证。结果分 status 与 admission 两个独立字段，VERIFIED 附带 SHA-256 证明引用。可作为 Python 库、CLI、自托管 API 或 Docker 镜像运行，提供 TypeScript/Go/Rust SDK，需自行部署在本地环境。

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

- 确定性引擎（SymPy/Z3/SQLGlot/AST）验证 LLM 输出，fail-closed 设计
- status 与 admission 双字段：VERIFIED 未必 ADMIT，附 SHA-256 proof_ref
- SQLGuard/SystemGuard/MCPPoisonGuard 等策略守卫本地无模型即可运行
- Python 库、CLI、自托管 API、Docker 镜像四种运行形态与三语言 SDK

## 适用场景

- 在执行前检查 LLM 生成的 SQL 是否有破坏性语句或注入模式
- 在运行前准入检查 LLM 生成的 Python 代码的白名单模块使用
- Agent 执行 shell 命令或文件访问前做路径与命令守卫检查
- 扫描 MCP 工具定义中的注入模式与越界 URL

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L14: QWED is an open-source (Apache-2.0) verification layer that checks claims in LLM and AI-agent output with determini
> L50: - **Checking LLM-generated SQL (text-to-SQL) before it runs.** `SQLVerifier` parses the query with SQLGlot and chec
> L58: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "QWED-AI/qwed-verification 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-11-27", "2026-12-18"]
    y-axis "stars" 77 --> 82
    line [78, 79, 80, 81, 81]
```

2026-11-19 78 → 2026-12-18 81（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9317f814eed6` · [字段定义](../../DATASET.md)*
