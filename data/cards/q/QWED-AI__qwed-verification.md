# QWED-AI/qwed-verification

⭐ 81 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/QWED-AI/qwed-verification) · [官网](https://docs.qwedai.tech) · 组织维护

**在 LLM/Agent 输出进入生产前做确定性校验的开源验证层**

QWED 以 Python 库、CLI、自托管 API 或 Docker 镜像形式运行，使用 SymPy、Z3、SQLGlot、Python AST 等确定性引擎校验 LLM 与 AI Agent 产出的数学声明、SQL、代码、schema 与工具调用，遵循 fail-closed 原则：无法证明的结果不标记为已验证。结果以 Verification Context v1.1 记录格式输出并带签名，状态与放行判定（status/admission）相互独立。限制包括：不校验意图、不覆盖所有领域、自然语言路由需调用外部 LLM 做翻译且该翻译本身未被验证。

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

- 基于 SymPy/Z3/SQLGlot/AST 的确定性验证引擎，fail-closed 设计
- 校验 LLM 生成的 SQL（注入模式、破坏性语句、schema 比对）与 Python 代码（标准库白名单）
- SystemGuard/MCPPoisonGuard 检查 Agent 工具调用与 MCP 工具定义中的注入模式
- 提供 TypeScript/Go/Rust SDK，结果以带签名的 Verification Context 文档记录

## 适用场景

- 在执行前拦截 LLM 生成的破坏性或注入 SQL
- 在生产运行前校验 Agent 的工具调用与 MCP 工具定义
- 为 AI 输出建立可审计的验证与放行记录

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: QWED is an open-source (Apache-2.0) verification layer that checks claims in LLM and AI-agent output with determini
> L45: - **Natural-language checks use an LLM to translate.** `/verify/natural_language` and `/verify/logic` ask the model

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `935ada55db7c` · [字段定义](../../DATASET.md)*
