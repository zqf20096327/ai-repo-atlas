# quanbao2603/prompt2aws

⭐ 20 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/quanbao2603/prompt2aws) · 个人维护

**本地优先的 AWS 架构语义工作台：设计、评审、仿真与导出**

Rust 编写的本地优先、面向 AWS 的语义架构工作台，提供 Local Web Canvas、CLI（40 命令）与 MCP Server（48 工具）三个入口，无需云账号即可运行。AI 部分通过 BYOK 接入多家模型，仅输出语义 TopPatch，布局由确定性 Rust 引擎完成；AI 编辑、漂移同步等操作均需人工审批。支持导入 Terraform/CloudFormation/Mermaid/Draw.io，提供 38 条 Well-Architected 规则评审、AWS 价格清单同步与本地沙箱部署仿真。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三入口共享单一 Rust 核心：Web Canvas、CLI 40 命令、MCP 48 工具
- AI 仅产出语义拓扑，布局由确定性引擎（LAYOUT_ENGINE_VERSION=2）生成
- 本地 SQLite 存储、零遥测、密钥经 OS Keyring 管理
- 50 个内置 AWS 模板与 38 条 Well-Architected 评审规则

## 适用场景

- 从自然语言、IaC 或架构截图生成 AWS 架构图并导出 PDF/SVG/Draw.io
- 对架构做 Well-Architected 评审、成本估算与故障注入仿真
- 通过 MCP Server 让外部 AI agent 操作架构设计与校验
- 对 Terraform/CloudFormation 做漂移检查与本地沙箱验证

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L28: `prompt2aws` is an open-source, **local-first, AWS-first semantic architecture workbench** written in Rust. One pur
> L35: - **Approval-Gated Safety:** AI edits, version restores, destructive deletes, cloud discovery imports, drift sync m
> L60: |**AI & Vision 2-Pass**|OpenAI & Compatible, Anthropic & Compatible, Gemini, AWS Bedrock, Ollama (local), Mock. Sup

## 星数曲线

```mermaid
xychart-beta
    title "quanbao2603/prompt2aws 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 21
    line [7, 13, 16, 18, 19, 20, 20]
```

2026-12-26 7 → 2027-01-02 20（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `eb12ec40d4bb` · [字段定义](../../DATASET.md)*
