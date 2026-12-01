# trustabl/trustabl-aws

⭐ 52 · Shell · NOASSERTION · 推送 2026-11-09 · [GitHub](https://github.com/trustabl/trustabl-aws) · 组织维护

**AWS CI/CD 中扫描 AI Agent 仓库可靠性问题的门禁工具**

面向使用各类 Agent SDK 构建的项目，在 AWS CodePipeline 与 CodeCatalyst 的 CI 构建中运行扫描：下载经 sha256 校验的上游 trustabl 二进制，生成 readiness 报告并输出 trustabl.json 与 SARIF 格式文件，按风险分与严重度阈值对构建做门禁判定。提供环境变量配置扫描目标、检测器子集、阈值与规则来源，结果可导入 AWS Security Hub。引擎版本默认锁定为固定 release 以保证结果可复现；分发方式为把扫描脚本 vendor 进用户仓库，无自助插件市场安装通道。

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

- 在 CodeBuild 中以 CodePipeline action 或 CodeCatalyst workflow 两种方式集成
- 扫描覆盖 Claude Agent SDK、OpenAI Agents SDK、Google ADK、LangChain、CrewAI 等构建的仓库
- 输出 SARIF/JSON/ASFF，支持按风险分与严重度阈值失败构建，可导入 AWS Security Hub
- 引擎版本与规则仓库支持 pin 与签名校验（嵌入 trust keyring）

## 适用场景

- 在 AWS CI/CD 流水线中给 Agent 项目加可靠性门禁
- 扫描团队 Agent 仓库并生成 SARIF 报告供安全平台消费
- 锁定引擎与规则版本以获得可复现的扫描结果

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: Catch AI-agent reliability issues before they ship, inside AWS CI/CD. Scans
> L6: Downloads the upstream `trustabl` release binary
> L8: `trustabl.sarif`, and gates the build on risk and severity.

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/trustabl-aws 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-27", "2026-12-01"]
    y-axis "stars" 46 --> 54
    line [48, 53, 47, 53, 52, 52]
```

2026-10-29 48 → 2026-12-01 52（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `14a3d4f45329` · [字段定义](../../DATASET.md)*
