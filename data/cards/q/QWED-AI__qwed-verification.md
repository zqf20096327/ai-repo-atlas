# QWED-AI/qwed-verification

⭐ 81 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/QWED-AI/qwed-verification) · [官网](https://docs.qwedai.tech) · 组织维护

**为开发者确定性核验 LLM 与 agent 输出的验证层**

QWED 是 Apache-2.0 的开源验证层，用 SymPy、Z3、SQLGlot、Python AST 等确定性引擎核验 LLM 生成的数学断言、代码、SQL、逻辑与 agent 工具调用，输出 VERIFIED/UNVERIFIABLE/BLOCKED 状态与 ADMIT/DENY 准入决定，无法核验的声明不标记为已验证（fail-closed）。可作 Python 库、CLI、自托管 API 或 Docker 镜像运行，附 TypeScript/Go/Rust SDK；自然语言与逻辑路径需配置模型做翻译，且该翻译本身不被核验。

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

- 确定性引擎（SymPy/Z3/SQLGlot/AST）核验 LLM 输出并给出 proof_ref 证据承诺
- status 与 admission 双字段设计，fail-closed：无法核验即不通过
- SystemGuard/MCPPoisonGuard 检查 agent shell 命令、文件路径与 MCP 工具定义
- 以 Python 库、CLI、自托管 API、Docker 镜像提供，附 TypeScript/Go/Rust SDK

## 适用场景

- 在执行前拦截 LLM 生成的破坏性 SQL 与注入语句
- 限制 LLM 生成 Python 只能使用白名单标准库模块
- 核验 agent 的工具调用与 MCP 工具定义中的注入模式

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: QWED is an open-source (Apache-2.0) verification layer that checks claims in LLM and AI-agent output with determini
> L50: - **Checking LLM-generated SQL (text-to-SQL) before it runs.** `SQLVerifier` parses the query with SQLGlot and chec
> L52: - **Checking an AI agent's tool calls and MCP tool definitions.** `SystemGuard` checks a shell command or a file pa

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e3b14eebbab0` · [字段定义](../../DATASET.md)*
