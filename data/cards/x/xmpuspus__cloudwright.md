# xmpuspus/cloudwright

⭐ 34 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/xmpuspus/cloudwright) · 个人维护

**自然语言生成云架构规格、成本与合规报告的 CLI**

面向云基础设施设计者与迁移规划者的 Python CLI：输入一句英文描述，生成类型化 YAML 规格、按组件/区域的成本明细、映射 HIPAA/SOC 2 等控制项的合规报告，以及 Terraform/OpenTofu/Pulumi/CloudFormation 代码；迁移功能以依赖图规划波次并用证据门校验。仅 design/modify/chat/adr 四个子命令调用模型 API，示例、review、成本、迁移校验可离线运行；导出内置安全默认项（S3 公共访问阻断、RDS 加密等），并提供 MCP server 供 11 种编码 agent 复用同一套检查。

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

- 一句描述生成规格、成本、控制项映射合规报告与 IaC 代码
- 覆盖 AWS/GCP/Azure/Databricks 共 114 个服务键
- 迁移规划器输出有序波次与 22 个证据门，可完全离线演示
- MCP server 暴露 31 个工具，适配 Claude Code/Cursor 等客户端

## 适用场景

- 上线前对设计做合规检查并拿到控制项编号
- 用自然语言起草三段式 Web 架构并导出 Terraform
- 规划本地机房到云的迁移波次并生成成本评估
- 对比设计方案与 tfstate 的漂移并折算成本

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L16: Cloudwright turns one line of English into a typed spec, a cost breakdown, a control-mapped compliance report,
> L19: `chat` and `adr` call a model. The plan command can use the network without a model API key.
> L42: For a new design from a description, set `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` first.

## 星数曲线

```mermaid
xychart-beta
    title "xmpuspus/cloudwright 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-20", "2027-01-02"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-12-04 33 → 2027-01-02 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `4fb1c6832054` · [字段定义](../../DATASET.md)*
