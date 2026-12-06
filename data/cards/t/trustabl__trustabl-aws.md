# trustabl/trustabl-aws

⭐ 52 · Shell · NOASSERTION · 推送 2026-12-01 · [GitHub](https://github.com/trustabl/trustabl-aws) · 组织维护

**在 AWS CI/CD 中扫描 AI Agent 仓库的可靠性问题**

面向在 AWS CodePipeline 与 CodeCatalyst 中构建 Agent 应用的团队：下载上游 trustabl 发布二进制（sha256 校验）后扫描 Agent 仓库，输出就绪度报告与 trustabl.json/SARIF 产物，并可按风险分与严重度阈值使构建失败。默认锁定引擎版本 v0.1.17 以保证结果可复现；规则通过内嵌信任密钥环校验，可配置禁止回退到未签名规则。发行方式为将 scan/ 目录 vendor 进用户仓库，AWS 无自助插件目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描 Claude Agent SDK、OpenAI Agents SDK、Google ADK、LangChain/LangGraph、CrewAI/AutoGen/AG2、Pydantic AI、Vercel AI SDK、MCP 构建 的 Agent 仓库
- 输出 trustabl.json 与 SARIF，可导入 AWS Security Hub（ASFF）
- 按 RISK_SCORE_THRESHOLD/SEVERITY_THRESHOLD 门禁构建，REPORT_ONLY 模式仅产出报告
- 引擎版本 pin 到具体 release 并做 sha256 校验；规则默认签名校验，可强制 REQUIRE_SIGNED

## 适用场景

- 在 CodePipeline 构建中拦截有可靠性隐患的 Agent 代码合并
- 将扫描发现以 ASFF 形式导入 Security Hub 集中查看
- 用锁定的引擎版本获得可复现的扫描结果并按严重度失败

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Catch AI-agent reliability issues before they ship, inside AWS CI/CD. Scans
> L6: Downloads the upstream `trustabl` release binary
> L10: One scanner (`scan/trustabl-scan.sh`), two integrations:

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/trustabl-aws 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-27", "2026-12-06"]
    y-axis "stars" 46 --> 54
    line [47, 53, 52, 52]
```

2026-11-06 47 → 2026-12-06 52（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ca2ce0d15e06` · [字段定义](../../DATASET.md)*
