# QWED-AI/qwed-verification

⭐ 84 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/QWED-AI/qwed-verification) · [官网](https://qwedai.tech) · 组织维护

**面向开发者的 LLM/Agent 输出确定性校验层**

以 Python 库、CLI、自托管 API 与 Docker 镜像形式运行的校验层：用 SymPy、Z3、SQLGlot、Python AST 等确定性引擎检查 LLM 产出的数学、逻辑、SQL 与 Python，政策守卫（SystemGuard、MCPPoisonGuard）在 agent 工具调用执行前检查 shell 命令、文件路径与 MCP 工具定义。设计为 fail closed：无法校验的声明不判为已验证。结果带 status 与 admission 两个字段及 SHA-256 证明引用；同时是 QWED 校验协议与 Verification Context 记录格式的参考实现，提供 TypeScript/Go/Rust SDK。自然语言与逻辑路径依赖所配置的模型做翻译，且该翻译本身不被校验。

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

- 确定性引擎（SymPy/Z3/SQLGlot/AST）检查 LLM 产出的数学、逻辑、SQL、Python
- 政策守卫在 agent 工具调用前检查命令、路径与 MCP 工具定义
- fail closed 设计：无法证明即不判 VERIFIED，结果带 SHA-256 proof_ref
- 提供 Python 库、CLI、自托管 API、Docker 镜像及 TypeScript/Go/Rust SDK

## 适用场景

- text-to-SQL 场景下在执行前拦截破坏性语句与注入模式
- 在运行前检查 LLM 生成的 Python 代码仅使用白名单模块
- 扫描 agent 的工具调用与 MCP 工具定义中的注入模式

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  Open-source verification for LLM and AI-agent output.
> L14: QWED is an open-source (Apache-2.0) verification layer that checks claims in LLM and AI-agent output with determini

## 星数曲线

```mermaid
xychart-beta
    title "QWED-AI/qwed-verification 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-22", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 80 --> 85
    line [81, 82, 83, 84, 84]
```

2026-12-02 81 → 2026-12-31 84（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0b24e3548d82` · [字段定义](../../DATASET.md)*
