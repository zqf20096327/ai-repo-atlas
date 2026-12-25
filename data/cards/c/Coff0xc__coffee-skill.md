# Coff0xc/coffee-skill

⭐ 20 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Coff0xc/coffee-skill) · 个人维护

**为 Codex/AgentSkills 助手提供可安装的技能工作流包**

面向 Codex / AgentSkills 兼容助手的可安装 SKILL.md 工作流包，覆盖软件工程、Agent/RAG、API/数据、UI 与 Office 产出、研究图表及授权范围内的安全审查等场景。机制包括：窄任务直接路由到具体技能，跨域任务由 skill-router 组合主/辅技能并定义阶段与门禁；产出需附证据（diff、截图、OOXML 结构检查等）；触发评测、质量评测、golden 响应与 CI 作为发布门禁。技能默认走快速规则路径，深引用按需加载。仓库源码可见但非开源许可，商业使用需书面授权。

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

- 可安装的 SKILL.md 工作流包，含 skill-router 自动组合主/辅技能
- 产出要求附证据：diff、截图、PPTX/DOCX/XLSX OOXML 结构检查
- 触发评测（131 个用例）、质量评测、golden 响应与 CI 发布门禁
- 快速规则优先，深引用按需加载以减少运行开销

## 适用场景

- 让 AI 助手以最小修复+验证的方式完成仓库修复任务
- 从 Markdown 大纲生成可编辑的 PPTX/DOCX/XLSX 并做结构校验
- 跨域任务由 router 自动编排多个技能并分阶段执行
- 授权范围内的安全审查与加固建议生成

## 场景标签

`提示工程` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L10: Turn Codex / AgentSkills-compatible assistants into reusable, verifiable, recoverable workflows without making ordi
> L12: `coffee-skill` is an installable `SKILL.md` workflow pack. It is built for the three failure modes that hurt agenti
> L21: This repository is publicly visible, but it is not open-source licensed. Personal learning, research, evaluation, a

## 星数曲线

```mermaid
xychart-beta
    title "Coff0xc/coffee-skill 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-25"]
    y-axis "stars" 16 --> 21
    line [17, 18, 19, 20, 20]
```

2026-11-26 17 → 2026-12-25 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2ac81c5e644b` · [字段定义](../../DATASET.md)*
