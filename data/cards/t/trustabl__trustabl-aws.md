# trustabl/trustabl-aws

⭐ 52 · Shell · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/trustabl/trustabl-aws) · 组织维护

**在 AWS CI/CD 中扫描 AI agent 仓库可靠性的工具**

运行于 AWS CodePipeline 与 CodeCatalyst 的 CI 扫描集成：扫描基于 Claude Agent SDK、OpenAI Agents SDK、Google ADK、LangChain、CrewAI、AutoGen、MCP 等构建的 agent 仓库，检测 agent 可靠性问题。流程为下载上游 trustabl 发布二进制（sha256 校验），输出 readiness 报告与 trustabl.json/SARIF 文件，并按风险分与严重级别阈值门禁构建。分发方式为将 scan 目录拷贝进用户仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描多种 agent 框架（Claude Agent SDK、LangChain、CrewAI、AutoGen、MCP 等）构建的仓库
- 输出 trustabl.json 与 SARIF 报告，并可导入 AWS Security Hub（ASFF）
- 按风险分数与严重级别阈值门禁 CI 构建（STRICT/THRESHOLD 环境变量）
- 下载二进制经 sha256 校验，规则默认经内嵌信任密钥环验证

## 适用场景

- 在 CodePipeline 中对 agent 仓库做可靠性检查并门禁合并
- 将 SARIF 发现导入 Security Hub 统一查看
- 固定规则版本实现可复现的扫描

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Catch AI-agent reliability issues before they ship, inside AWS CI/CD. Scans
> L4: agent repos built on the Claude Agent SDK, OpenAI Agents SDK, Google ADK,
> L5: LangChain, LangGraph, CrewAI, AutoGen, AG2, Pydantic AI, Vercel AI SDK, and MCP.
> L8: `trustabl.sarif`, and gates the build on risk and severity.

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/trustabl-aws 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-27", "2026-12-20"]
    y-axis "stars" 51 --> 54
    line [53, 52, 52]
```

2026-11-21 53 → 2026-12-20 52（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2a206a7d38a5` · [字段定义](../../DATASET.md)*
