# akanthed/SecureAI-Scan

⭐ 26 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/akanthed/SecureAI-Scan) · [官网](https://www.npmjs.com/package/secureai-scan) · 个人维护

**给开发者离线扫描 AI/LLM 相关代码中的安全漏洞**

离线 CLI 静态扫描器，检测与 LLM/MCP/RAG/Agent Skills 交互代码中的风险：prompt injection、MCP 命令注入与路径穿越、工具投毒、RAG 数据泄漏、输出处理不当等，每条发现附 source→sink 污染追踪与证据分级（proven/likely/heuristic）。支持 TypeScript/JavaScript/Python 与 MCP 配置，可审计本机已装 MCP 服务器与技能，提供 SARIF/JSON/Markdown/HTML 报告与 GitHub Action、pre-commit 集成。扫描在本地完成，不联网上传；依赖需经 import 解析到真实 SDK 才判定为 LLM 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 54 条规则映射 OWASP LLM Top 10 (2026)、ASI 与 MCP Top 10
- 每条发现带证据分级与 source→sink 数据流追踪
- 离线运行，无账号、不上传代码
- 覆盖 MCP 配置、Agent Skills、RAG/向量库与已知恶意包

## 适用场景

- 在 CI 或 pre-commit 中拦截 MCP 命令注入与 prompt injection 风险
- 克隆他人项目后先扫描再让 agent 打开
- 审计本机已信任的 MCP 服务器与 ~/.claude/skills 技能
- 安装前检查 npm 包或 GitHub 仓库中的 MCP 服务器/技能

## 场景标签

 · 领域:开发者工具/安全

## 证据(README 行号)

> L14: **An offline scanner for the code that talks to LLMs, MCP servers, vector stores, and Agent Skills. It finds prompt
> L52: - **A call is only an "LLM call" if it resolves through your imports to a real SDK** (`openai`, `@anthropic-ai/sdk`
> L120: **54 rules** mapped to the OWASP Top 10 for LLM Applications (2026), the Agentic (ASI) list, and the OWASP MCP Top

## 星数曲线

```mermaid
xychart-beta
    title "akanthed/SecureAI-Scan 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-26"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-27 25 → 2026-12-26 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `80499a30db7d` · [字段定义](../../DATASET.md)*
