# QWED-AI/qwed-verification

⭐ 81 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/QWED-AI/qwed-verification) · [官网](https://docs.qwedai.tech) · 组织维护

**给 LLM/Agent 输出做确定性校验的开源验证层**

以 Python 库、CLI、自托管 API 与 Docker 镜像形式运行的验证基础设施：用 SymPy、Z3、SQLGlot、Python AST 等确定性引擎核对 LLM/Agent 输出中的数学、代码、SQL、逻辑等声明，输出 status 与 admission 两级判定，失败时 fail-closed，VERIFIED 结果附带 SHA-256 证据引用并写入 Verification Context 签名文档。面向在生产前核验模型输出的开发者；README 明确不检查意图、不覆盖所有领域、自然语言/逻辑路径需配置模型做翻译且翻译本身不被校验。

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

- 用 SymPy/Z3/SQLGlot/Python AST 等确定性引擎校验 LLM 输出
- status（VERIFIED/UNVERIFIABLE/BLOCKED）与 admission（ADMIT/BLOCKED）分离的判定机制，fail-closed 设计
- 提供 Python/CLI/自托管 API/Docker 四种运行形态及 TypeScript/Go/Rust SDK
- SystemGuard、MCPPoisonGuard 等策略守卫校验 Agent 工具调用与 MCP 工具定义

## 适用场景

- 在 LLM 生成的 SQL 执行前检查破坏性语句与注入模式
- 在运行前限制 LLM 生成 Python 的标准库模块与内建调用
- 在 Agent 调用 shell 命令或接入 MCP 工具前做安全筛查

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: QWED is an open-source (Apache-2.0) verification layer that checks claims in LLM and AI-agent output with determini
> L50: - **Checking LLM-generated SQL (text-to-SQL) before it runs.** `SQLVerifier` parses the query with SQLGlot and chec
> L100: `qwed init` supports `--provider nvidia | openai | anthropic | gemini | custom` (any OpenAI-compatible endpoint) a

## 星数曲线

```mermaid
xychart-beta
    title "QWED-AI/qwed-verification 星数(近 8 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-26", "2026-11-27", "2026-12-10"]
    y-axis "stars" 63 --> 82
    line [64, 73, 77, 78, 79, 80, 81, 81]
```

2026-11-11 64 → 2026-12-10 81（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `bcbc0391a108` · [字段定义](../../DATASET.md)*
