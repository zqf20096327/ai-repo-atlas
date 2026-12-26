# trustabl/trustabl-azure-devops

⭐ 26 · TypeScript · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/trustabl/trustabl-azure-devops) · 组织维护

**在 Azure Pipelines 中扫描 AI agent 仓库可靠性问题的 CI 任务**

Azure DevOps 流水线任务，封装 trustabl 命令行扫描器：检测源码中 tools、agents、subagents 与 MCP server，计算 readiness/risk 分数，可按分数或严重级别阈值使构建失败，并发布 JSON/SARIF 工件、运行摘要与输出变量。任务在 Linux/Windows/macOS agent 上下载官方 release 二进制并做 sha256 校验。可选 AI enrichment 步骤对 findings 生成解释与修复建议，需自带 Anthropic API key；enrichment 为 best-effort，失败不影响扫描与门禁结果。本扩展为专有许可，仅允许安装使用，不允许复制、分叉或再分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描 agent/tools/MCP server 并输出 readiness 与 risk 分数
- 按 risk 分数或严重级别阈值使流水线失败（可选）
- 发布 trustabl.json + trustabl.sarif 工件与 markdown 运行摘要
- 可选 AI enrichment 生成解释与修复建议（BYOK，当前支持 Anthropic）

## 适用场景

- 在 Azure Pipelines 中对 AI agent 仓库做可靠性扫描门禁
- 将扫描结果以 SARIF/JSON 工件形式沉淀到流水线
- 用 LLM 为扫描发现补充解释与修复建议

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: An Azure Pipelines task that runs trustabl,
> L24: - Downloads the official `trustabl` release binary (Linux / Windows / macOS agents) and verifies its sha256 against
> L26: - Computes a **readiness** score and its inverse **risk** score.

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/trustabl-azure-devops 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-24", "2026-12-26"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-27 25 → 2026-12-26 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `31e227d6f4df` · [字段定义](../../DATASET.md)*
