# elevanaltd/octave-mcp

⭐ 53 · Python · Apache-2.0 · 推送 2026-11-19 · [GitHub](https://github.com/elevanaltd/octave-mcp) · 组织维护

**面向 LLM 流水线的结构化文档格式与 MCP 服务器**

OCTAVE 是一种结构化文档格式，配套提供 MCP 服务器与 CLI：文档规范化到唯一规范形式、按内联 schema 校验、记录每次转换并生成修复日志与损失清单；提供三级受控压缩（LOSSLESS/CONSERVATIVE/AGGRESSIVE），并可将 schema 约束编译为 GBNF 语法用于解码期约束生成。面向生产工程师、研究者与 AI agent 三类读者，附 PITH 写作规范。适用于多 agent 交接、决策日志等场景，作者明示不适合单步提示与自由散文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 幂等的规范化输出，附带修复日志与损失清单
- schema 约束编译为 GBNF 语法，可在解码期约束生成
- MCP 工具：validate/write/eject/compile_grammar，支持 stdio 与 HTTP 传输
- 兼容 llama.cpp 的语法约束后端

## 适用场景

- 文档在多个 agent、工具或压缩步骤之间流转时保持可审计
- 管理决策日志、协调简报与审计追踪
- 控制 token 成本较高的系统提示与参考文档

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Deterministic document infrastructure for LLM pipelines.** Canonicalization, schema validation, grammar compilatio
> L24: OCTAVE is a structured document format with an MCP server and CLI. Documents normalise to a single canonical form, 
> L96: ### MCP Tools

## 星数曲线

```mermaid
xychart-beta
    title "elevanaltd/octave-mcp 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-10", "2026-11-12", "2026-11-25", "2026-12-05"]
    y-axis "stars" 51 --> 55
    line [54, 53, 52, 53, 53]
```

2026-11-02 54 → 2026-12-05 53（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6bced8757ef8` · [字段定义](../../DATASET.md)*
