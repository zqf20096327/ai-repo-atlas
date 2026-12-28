# QWED-AI/qwed-verification

⭐ 83 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/QWED-AI/qwed-verification) · [官网](https://qwedai.tech) · 组织维护

**给 LLM 与 AI agent 输出做确定性校验的开源验证层**

以 Python 库、CLI、自托管 API 与 Docker 镜像形式运行的验证层：用 SymPy、Z3、SQLGlot、Python AST 等确定性引擎检查 LLM 输出中的数学、逻辑、SQL 与 Python 声明，策略守卫在 agent 工具调用执行前进行检查，采用 fail-closed 设计，验证结果带 SHA-256 证明引用并遵循 Verification Context 记录格式。自然语言检查依赖用户配置的模型做形式化翻译。明确不检查意图、不覆盖全部领域、不做语气/毒性检查。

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

- 确定性引擎（SymPy/Z3/SQLGlot/Python AST）校验数学、逻辑、SQL、Python
- agent 工具调用与 MCP 工具定义的执行前策略守卫（SystemGuard/MCPPoisonGuard）
- status 与 admission 双字段裁决，fail-closed 设计，结果带 SHA-256 proof_ref
- 提供 TypeScript/Go/Rust SDK、CLI（qwed init/doctor/test）与 Docker 自托管部署

## 适用场景

- text-to-SQL 查询在执行前检查破坏性语句与注入模式
- LLM 生成的 Python 代码运行前做标准库白名单校验
- agent 调用 shell/文件操作前检查命令与路径
- 扫描 MCP 工具定义中的注入模式与越界 URL

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: QWED is an open-source (Apache-2.0) verification layer that checks claims in LLM and AI-agent output with determini
> L56: QWED's proof engines decide with parsers and solvers and deny what they cannot prove, but each proves only what it 

## 星数曲线

```mermaid
xychart-beta
    title "QWED-AI/qwed-verification 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-22", "2026-12-23", "2026-12-28"]
    y-axis "stars" 80 --> 84
    line [81, 82, 83, 83]
```

2026-11-29 81 → 2026-12-28 83（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `bf9cc2320998` · [字段定义](../../DATASET.md)*
