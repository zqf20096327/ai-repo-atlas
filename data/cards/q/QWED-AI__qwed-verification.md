# QWED-AI/qwed-verification

⭐ 83 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/QWED-AI/qwed-verification) · [官网](https://qwedai.tech) · 组织维护

**面向 LLM/AI-Agent 输出的确定性校验层：验证数学、逻辑、SQL、代码**

以 Python 库、CLI、自托管 API 和 Docker 镜像形式运行在用户自有环境中的校验层：用 SymPy、Z3、SQLGlot、Python AST 等确定性引擎检查 LLM 生成的数学、逻辑、SQL 与 Python，policy 守卫在 Agent 工具调用执行前进行检查，设计为 fail closed（无法验证则不得视为已验证）。每个校验结果携带 SHA-256 证明引用，并提供 Verification Context 签名文档格式。面向需要核验模型输出的开发与安全团队。限制：不校验意图，不覆盖所有领域，自然语言校验依赖外部 LLM 翻译且翻译本身未被验证。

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

- SymPy/Z3/SQLGlot/Python AST 确定性引擎校验 LLM 输出，结果带 SHA-256 proof_ref
- SystemGuard/MCPPoisonGuard 在 Agent 执行前检查工具调用与 MCP 工具定义
- status 与 admission 双字段设计，fail closed 语义
- 提供 Python/CLI/自托管 API/Docker 及 TypeScript/Go/Rust SDK

## 适用场景

- 在执行前拦截 LLM 生成的破坏性 SQL 语句
- 沙箱化检查 AI Agent 的 shell 命令与文件访问
- 校验 text-to-SQL 与生成代码的安全性

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: QWED is an open-source (Apache-2.0) verification layer that checks claims in LLM and AI-agent output with determini
> L56: QWED's proof engines decide with parsers and solvers and deny what they cannot prove, but each proves only what it 

## 星数曲线

```mermaid
xychart-beta
    title "QWED-AI/qwed-verification 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 79 --> 84
    line [80, 81, 82, 83, 83]
```

2026-11-26 80 → 2026-12-25 83（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fa26ca1d8b7c` · [字段定义](../../DATASET.md)*
