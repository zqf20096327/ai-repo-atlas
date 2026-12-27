# QWED-AI/qwed-verification

⭐ 83 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/QWED-AI/qwed-verification) · [官网](https://qwedai.tech) · 组织维护

**给 LLM 与 AI Agent 输出做确定性验证的校验层**

以 Python 库、CLI、自托管 API 和 Docker 镜像形式部署在用户自有环境中的验证层：用 SymPy、Z3、SQLGlot、Python AST 等确定性引擎检查 LLM 生成的数学、逻辑、SQL 与 Python 声明，策略守卫在 Agent 工具调用执行前进行规则检查。结果区分 status 与 admission 两级判定，验证结果以带签名的 Verification Context 文档格式记录。设计为 fail closed：无法验证的声明不标记为已验证。README 明确列出不检查意图、不覆盖所有领域、自然语言翻译本身不被验证等限制。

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

- SymPy/Z3/SQLGlot/Python AST 确定性引擎验证数学、逻辑、SQL、Python
- SystemGuard 与 MCPPoisonGuard 在 Agent 工具调用与 MCP 工具定义执行前检查
- status 与 admission 分离的判定模型，带 SHA-256 proof_ref 证据承诺
- 提供 TypeScript/Go/Rust SDK 与 LangChain/CrewAI/LlamaIndex 集成

## 适用场景

- 在 LLM 生成的 SQL 执行前检查破坏性语句与注入模式
- 在 Agent 运行 shell 命令或访问文件路径前做策略检查
- 扫描 MCP 工具定义中的注入模式与越界 URL
- 自托管验证 API 对不可信输入做时间与内存限制的检查

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: QWED is an open-source (Apache-2.0) verification layer that checks claims in LLM and AI-agent output with determini
> L45: - **Natural-language checks use an LLM to translate.** `/verify/natural_language` and `/verify/logic` ask the model

## 星数曲线

```mermaid
xychart-beta
    title "QWED-AI/qwed-verification 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-22", "2026-12-23", "2026-12-27"]
    y-axis "stars" 80 --> 84
    line [81, 82, 83, 83]
```

2026-11-28 81 → 2026-12-27 83（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `59bdafad336e` · [字段定义](../../DATASET.md)*
