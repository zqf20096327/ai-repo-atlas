# QWED-AI/qwed-verification

⭐ 81 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/QWED-AI/qwed-verification) · [官网](https://docs.qwedai.tech) · 组织维护

**给 LLM 与 agent 输出做确定性验证的开源验证层**

以 Python 库、CLI、自托管 API 与 Docker 镜像形式运行在用户自有环境中的验证层：用 SymPy、Z3、SQLGlot、Python AST 等确定性引擎核查 LLM 与 agent 输出中的声明（数学、SQL、代码、schema、逻辑），结果区分 status（VERIFIED/UNVERIFIABLE/BLOCKED）与 admission（ADMIT/BLOCKED）两个独立字段，无法证明即拒绝放行（fail closed）。提供 TypeScript/Go/Rust SDK、签名的 Verification Context v1.1 记录格式与 LangChain/CrewAI/LlamaIndex 集成；自然语言与逻辑路线依赖用户配置的模型做翻译且翻译本身不被验证。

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

- SymPy/Z3/SQLGlot/AST 等确定性引擎，fail closed：无法核查的声明不标记为已验证
- status 与 admission 双字段分离，VERIFIED 附带 SHA-256 proof_ref 证据承诺
- SystemGuard 检查 agent 的 shell 命令与文件路径，MCPPoisonGuard 扫描 MCP 工具定义的注入模式
- Python 库、CLI、FastAPI 自托管 API、Docker 镜像及 TS/Go/Rust SDK 多形态分发

## 适用场景

- 在执行前核查 LLM 生成的 SQL 是否有破坏性语句或注入模式
- 放行 LLM 生成的 Python 前检查其用到的模块与 builtins 是否在白名单内
- 拦截 agent 的危险工具调用与 MCP 工具定义中的注入
- 为验证结果留存带签名的审计记录文档

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L14: QWED is an open-source (Apache-2.0) verification layer that checks claims in LLM and AI-agent output with determini
> L45: - **Natural-language checks use an LLM to translate.** `/verify/natural_language` and `/verify/logic` ask the model

## 星数曲线

```mermaid
xychart-beta
    title "QWED-AI/qwed-verification 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-27", "2026-12-20"]
    y-axis "stars" 78 --> 82
    line [79, 80, 81, 81]
```

2026-11-21 79 → 2026-12-20 81（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `af897c49c733` · [字段定义](../../DATASET.md)*
