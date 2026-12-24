# xmpuspus/cloudwright

⭐ 34 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/xmpuspus/cloudwright) · 个人维护

**给云架构开发者：自然语言生成 Terraform、成本与合规报告的 CLI**

把一行自然语言描述转成类型化 YAML 规格、区域感知的成本分解、映射到 HIPAA/SOC 2 等控制 ID 的合规报告，以及 Terraform/OpenTofu/Pulumi/CloudFormation 基础设施代码。覆盖 AWS、GCP、Azure 与 Databricks 共 114 个 service key。仅 design/modify/chat/adr 四个命令调用模型，review/compliance/plan 等离线命令无需 API key。提供 Python API 与 MCP server，可通过 integrate 命令接入多款编码 agent。Python 3.12+，MIT 许可。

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

- 自然语言生成 typed spec、成本分解、控制映射合规报告与基础设施代码
- HIPAA/SOC 2/PCI-DSS/FedRAMP/GDPR/ISO 27001/NIST 800-53 控制 ID 映射，部署前检查
- MCP server 暴露 24 个工具，经 integrate 命令接入 11 款编码 agent
- 迁移规划基于依赖图分波次执行，阻塞证据缺失时迁移验证返回退出码 2

## 适用场景

- 用自然语言起草带成本与合规控制的云架构规格
- 迁移规划前生成带证据门槛的分波次方案
- 在编码 agent 内运行同一套设计与合规检查

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L15: Cloudwright turns one line of English into a typed spec, a cost breakdown, a control-mapped compliance report,
> L17: and evidence gates. It covers AWS, GCP, Azure and Databricks across 114 service keys. Only `design`, `modify`,

## 星数曲线

```mermaid
xychart-beta
    title "xmpuspus/cloudwright 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-20", "2026-12-24"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-25 33 → 2026-12-24 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ca0ad5bd41de` · [字段定义](../../DATASET.md)*
