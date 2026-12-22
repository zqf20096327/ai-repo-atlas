# xmpuspus/cloudwright

⭐ 34 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/xmpuspus/cloudwright) · 个人维护

**自然语言生成云架构的终端工具：输出规格、成本与合规报告**

终端 CLI 工具，把一句自然语言描述转为类型化 YAML 规格、按区域和组件的成本明细、映射到 HIPAA/SOC 2 等框架控制 ID 的合规报告，以及 Terraform/OpenTofu/Pulumi/CloudFormation 代码。仅 design、modify、chat、adr 四个命令调用模型；review、compliance、plan、migrate 等不调用模型。提供 MCP server（24 个工具、10 个工具组）供编码 agent 调用，迁移计划以证据门控决定是否可关闭。需 Python 3.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言生成类型化规格、成本明细与控制 ID 映射的合规报告
- 导出 Terraform、OpenTofu、Pulumi 与 CloudFormation 代码
- MCP server 支持 11 种编码 agent 接入，暴露 24 个工具
- 迁移计划采用证据门控，缺失阻断性证据则返回非关闭结果

## 适用场景

- 从一句需求描述生成云架构规格与 Terraform 代码
- 部署前按 HIPAA/SOC 2/PCI-DSS 等框架做控制项检查
- 规划本地到云或跨云迁移的分波次计划与成本估算
- 让编码 agent 通过 MCP 在自身流程中调用同一套检查

## 场景标签

`代码生成` `AI 助手` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L15: Cloudwright turns one line of English into a typed spec, a cost breakdown, a control-mapped compliance report,
> L17: and evidence gates. It covers AWS, GCP, Azure and Databricks across 114 service keys. Only `design`, `modify`,
> L158: - Models: Anthropic (Claude Sonnet, Haiku) and OpenAI (GPT-5+ family), auto-detected from env.

## 星数曲线

```mermaid
xychart-beta
    title "xmpuspus/cloudwright 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-20", "2026-12-22"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-23 33 → 2026-12-22 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d5da057ed8f3` · [字段定义](../../DATASET.md)*
