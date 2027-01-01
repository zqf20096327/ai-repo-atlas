# sattyamjjain/agent-audit-kit

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/sattyamjjain/agent-audit-kit) · [官网](https://auditkit.sattyamjjain.in) · 个人维护

**给 AI agent/MCP 流水线做离线安全扫描的 CLI 工具**

面向 MCP 连接的 AI agent 流水线的静态安全扫描器：内置 863 条规则（427 条检测规则、436 条按 CVE 的版本钉死），覆盖 MCP 配置、供应链、工具投毒、密钥暴露、污点分析等 14 类；发现项映射到 18 个合规框架及 OWASP Agentic/MCP Top 10，输出 SARIF、PDF、SBOM 与 OpenVEX。通过 uvx/pipx/pip/Docker 提供，支持 pre-commit 钩子、GitHub Action 与六款编码助手的插件集成。完全离线运行、无遥测、无模型参与；`--llm-scan` 为可选模式且仅对 MCP 工具描述测过。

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

- 863 条规则/14 类，发现项映射 18 个合规框架与 OWASP Agentic Top 10
- 完全离线运行，同一输入产出确定性结果（20/20 一致）
- 提供 pre-commit 钩子、GitHub Action（SARIF）与浏览器 playground
- pin/verify 机制检测工具表面在批准后被更改

## 适用场景

- CI 中扫描仓库内 MCP 配置与 agent 指令文件的安全隐患
- 生成映射 EU AI Act 等框架条款的合规证据报告
- 提交前拦截硬编码密钥与高危 MCP server 配置

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L19: Static security scanner for MCP-connected AI agent pipelines. It finds
> L24: It runs fully offline on Linux, macOS and Windows. No account, no telemetry, no
> L25: model in the loop.

## 星数曲线

```mermaid
xychart-beta
    title "sattyamjjain/agent-audit-kit 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-02 12 → 2027-01-01 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d364191fdaa2` · [字段定义](../../DATASET.md)*
