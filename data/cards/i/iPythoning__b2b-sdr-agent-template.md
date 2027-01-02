# iPythoning/b2b-sdr-agent-template

⭐ 205 · Shell · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/iPythoning/b2b-sdr-agent-template) · [官网](https://pulseagent.io/audit) · 个人维护

**面向 B2B 销售的六角色 AI SDR 代理模板**

以 Markdown+shell 打包的 10 阶段 B2B 销售代理模板：线索获取、BANT 资质判定、CRM 录入、调研补全、报价、谈判、报表、培育、冷邮件、多渠道编排（WhatsApp/Email/Telegram），含 14 项定时任务、5 维 ICP 动态评分与 4 层记忆架构（MemOS/摘要/ChromaDB/CRM 快照）。通过渲染脚本生成上下文包，可加载到 OpenClaw、Claude Code、Codex、Cursor、Gemini CLI、Hermes 等运行时；提供 OpenClaw/Hermes 一条命令安装及 VPS 参考部署。托管版在 pulseagent.io 从 $49/mo 提供，本仓库可自托管，MIT + No Claude 许可。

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

- 10 阶段销售流水线与 14 项自动化定时检查
- 4 层防遗忘记忆系统（MemOS + 主动摘要 + ChromaDB + CRM 快照）
- 同一上下文可加载到 OpenClaw/Claude Code/Codex/Cursor/Gemini CLI/Hermes 等运行时
- 7 层上下文系统，全部为可自定义的 Markdown 文件

## 适用场景

- 在 WhatsApp/Telegram/邮件上自动接待与转化 B2B 询盘
- 自动执行冷邮件序列与多渠道跟进培育
- 每天生成销售管线报告并标记停滞线索

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: **An open-source AI sales team for B2B.** Six digital workers — prospecting, research, outreach, qualification, str
> L54: The same 10-stage SDR workflow is packaged here as plain Markdown + shell. Inspect it, fork it, run it on your own 
> L56: **Runtime-agnostic by design.** Load the same context into OpenClaw, Claude Code, Codex, Cursor, Gemini CLI, Hermes

## 星数曲线

```mermaid
xychart-beta
    title "iPythoning/b2b-sdr-agent-template 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 193 --> 206
    line [194, 195, 196, 197, 198, 199, 200, 201, 202, 203, 204, 205, 205]
```

2026-12-03 194 → 2027-01-02 205（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a5fb0ea6c38d` · [字段定义](../../DATASET.md)*
