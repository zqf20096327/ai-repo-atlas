# xmpuspus/cloudwright

⭐ 34 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/xmpuspus/cloudwright) · 个人维护

**用自然语言生成云架构规格、成本估算、合规报告与 Terraform**

CLI 工具：输入一句英文需求，产出可提交 diff 的类型化 YAML 规格、按组件和区域的成本分解、映射到 HIPAA/SOC 2 等控制 ID 的合规报告，以及 Terraform/OpenTofu/Pulumi/CloudFormation 代码。迁移规划以依赖图组织波次并用证据门控关闭。仅 design/modify/chat/adr 四个命令调用模型，review/plan 等无需 API key。提供 MCP server 供 11 种编码 agent 接入，及 Python API 与 Web 画布。要求 Python 3.12+。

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

- 一句自然语言生成规格、成本、合规报告与基础设施代码
- 覆盖 AWS/GCP/Azure/Databricks 共 114 个 service keys
- MCP server 暴露 25 个工具，支持 Claude Code、Cursor 等 11 种编码 agent
- 导出带安全默认值：S3 公共访问阻止、RDS 加密多 AZ、IMDSv2

## 适用场景

- 上线前对架构规格做合规控制映射与评分
- 用自然语言快速产出多云 Terraform 与成本估算
- 规划并验证迁移波次，缺失证据时阻止关闭

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L12: cloudwright design "HIPAA healthcare API on AWS with Postgres and Redis"
> L15: Cloudwright turns one line of English into a typed spec, a cost breakdown, a control-mapped compliance report,
> L44: Add `--json` before any subcommand for machine-readable output, or `--stream` to watch tokens arrive. Set `ANTHROPI

## 星数曲线

```mermaid
xychart-beta
    title "xmpuspus/cloudwright 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-20", "2026-12-25"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-26 33 → 2026-12-25 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8a9ecb966c86` · [字段定义](../../DATASET.md)*
