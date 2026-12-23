# iPythoning/b2b-sdr-agent-template

⭐ 201 · Shell · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/iPythoning/b2b-sdr-agent-template) · [官网](https://pulseagent.io/audit) · 个人维护 · 中文 README

**B2B 销售团队的 AI SDR 模板：六名数字工人跑完整销售流程**

一个以 Markdown + shell 打包的开源 B2B 销售 Agent 模板，将 10 阶段 SDR 工作流（线索捕获、BANT 资格审定、CRM 录入、调研富化、报价、谈判、报告、培育、冷邮件、多渠道编排）组织为 7 层上下文文件。设计上与运行时无关：同一份上下文可加载到 OpenClaw、Claude Code、Codex、Cursor、Gemini CLI 等 agent 运行时。提供 WhatsApp、Telegram、邮件通道、14 项定时检查、4 层记忆（MemOS/摘要/ChromaDB/CRM 快照）与 ICP 动态评分；另有 pulseagent.io 托管版（$49/mo 起），自托管免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 名数字工人覆盖勘探、调研、触达、资格审定、策略、成交六种角色
- 10 阶段销售流水线 + 14 项定时任务（报告、跟进、渠道切换、备份）
- 4 层反遗忘记忆架构：MemOS、主动摘要、ChromaDB、CRM 快照
- 运行时无关：脚本一键渲染 7 层上下文，适配 7 种 agent 运行时

## 适用场景

- 在自有服务器上运行 24/7 的 WhatsApp/邮件/Telegram 销售代理
- 用 BANT 对话与 ICP 评分自动筛选入站线索
- 生成多语言 PDF 报价单并跟进谈判与催单
- 定制自己的销售上下文文件后接入已有 agent 运行时

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: **An open-source AI sales team for B2B.** Six digital workers — prospecting, research, outreach, qualification, str
> L56: **Runtime-agnostic by design.** Load the same context into OpenClaw, Claude Code, Codex, Cursor, Gemini CLI, Hermes

## 星数曲线

```mermaid
xychart-beta
    title "iPythoning/b2b-sdr-agent-template 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-21", "2026-12-23"]
    y-axis "stars" 191 --> 202
    line [192, 193, 194, 195, 196, 197, 198, 199, 200, 201]
```

2026-11-24 192 → 2026-12-23 201（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1ebc80840239` · [字段定义](../../DATASET.md)*
