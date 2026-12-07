# QWED-AI/qwed-verification

⭐ 81 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/QWED-AI/qwed-verification) · [官网](https://docs.qwedai.tech) · 组织维护

**面向 AI Agent 的 LLM 输出确定性验证层：生产执行前核验**

以 Apache-2.0 开源的验证基础设施，用确定性引擎（SymPy、Z3、SQLGlot、Python AST）核验 LLM 与 Agent 输出中的声明，包括 SQL、代码、逻辑与自然语言翻译结果；设计为 fail-closed，无法核验的声明不会标记为已验证，结果分 status 与 admission 两层，VERIFIED 附 SHA-256 证据承诺。以 Python 库、CLI、自托管 API 或 Docker 镜像运行，提供 TypeScript/Go/Rust SDK，并定义 Verification Context 签名记录格式。限制：不核验意图、不覆盖全部领域、自然语言翻译本身未经核验。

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

- SymPy/Z3/SQLGlot/AST 确定性引擎，fail-closed 设计
- status 与 admission 双字段：已验证≠可执行
- SystemGuard/MCPPoisonGuard 核验 Agent 工具调用与 MCP 定义
- pip/CLI/Docker 自托管 API 及三语言 SDK

## 适用场景

- LLM 生成的 SQL 执行前检查破坏性语句与注入模式
- Agent 执行 shell 命令或调用工具前做策略核验
- 自托管验证 API 接入生产流水线核验模型输出

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: QWED is an open-source (Apache-2.0) verification layer that checks claims in LLM and AI-agent output with determini
> L58: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "QWED-AI/qwed-verification 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-26", "2026-11-27", "2026-12-07"]
    y-axis "stars" 59 --> 83
    line [61, 64, 73, 77, 78, 79, 80, 81, 81]
```

2026-11-07 61 → 2026-12-07 81（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8fa8388add6b` · [字段定义](../../DATASET.md)*
