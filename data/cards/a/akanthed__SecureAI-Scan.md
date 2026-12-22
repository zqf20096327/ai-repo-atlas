# akanthed/SecureAI-Scan

⭐ 26 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/akanthed/SecureAI-Scan) · [官网](https://www.npmjs.com/package/secureai-scan) · 个人维护

**离线扫描器：检测代码中 LLM/MCP/RAG 相关安全漏洞**

面向与 LLM、MCP 服务器、向量存储和 Agent Skills 交互的代码的离线安全扫描器，检测提示注入、MCP 命令注入与路径穿越、RAG 数据泄漏、被投毒的 Skill 等，每条发现附 source→sink 污点追踪证据。提供 48 条规则并映射到 OWASP LLM Top 10（2026）、ASI 与 MCP Top 10，输出 SARIF/JSON/Markdown/HTML 报告。默认扫描只报告可证明的发现，全部离线运行、不上传数据；支持 MCP 客户端已安装配置审计与安装前扫描。维护者为个人，声明无 SLA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 48 条规则映射 OWASP LLM Top 10（2026）、ASI 与 MCP Top 10
- source→sink 污点追踪与三级证据分层（proven/likely/heuristic）
- 支持 scan/installed/skill/mcp 子命令，全部离线运行，默认不上传数据
- 可输出 SARIF（GitHub code scanning）、JSON、Markdown、HTML 与 AI-BOM 报告

## 适用场景

- 在 CI 中对 LLM 应用代码做提示注入与 MCP 漏洞扫描
- 审计本机 MCP 客户端（Claude Desktop、Cursor 等）已安装的服务器与技能
- 安装新的 Agent Skill 或 MCP 服务器前先做安全检查
- 生成 AI 组件清单（AI-BOM）与 OWASP 威胁模型报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: **An offline scanner for the code that talks to LLMs, MCP servers, vector stores, and Agent Skills. It finds prompt
> L16: A default scan reports only what it can prove. No account, no upload, nothing leaves your machine. TypeScript, Java
> L110: **48 rules** mapped to the OWASP Top 10 for LLM Applications (2026), the Agentic (ASI) list, and the OWASP MCP Top

## 星数曲线

```mermaid
xychart-beta
    title "akanthed/SecureAI-Scan 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-09", "2026-12-22"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-23 25 → 2026-12-22 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `88a47d8b43c6` · [字段定义](../../DATASET.md)*
