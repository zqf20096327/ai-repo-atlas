# rfxn/rdf

⭐ 21 · Shell · GPL-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/rfxn/rdf) · [官网](https://rfxn.github.io/rdf/) · 个人维护

**为 AI 编码 agent 建立项目规范治理的框架**

RDF (rfxn Development Framework) 是一套面向 AI 编码工具的规范驱动治理框架：检测仓库技术栈后生成项目治理文件，将每次变更按 spec→plan→build→ship 流水线推进，并按变更规模配置评审门禁（含对抗式 review、测试输出与提交哈希等证据）。支持为 Claude Code、Codex、Antigravity CLI 等工具生成配置，提供 38 个斜杠命令与 rdf CLI，本地运行不外传数据。依赖 git、bash 3.2+、jq 与一个 AI 编码工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- spec-to-ship 流水线与按变更规模缩放的评审门禁
- 七类通用 agent 配合仓库级治理文件工作
- 支持 Claude Code、Codex、Antigravity CLI 及 AGENTS.md 工具
- rdf tokens 从本地 transcripts 统计用量，数据不出本机

## 适用场景

- 让 AI 编码 agent 在每个任务前遵守项目规范
- 对 AI 产出的 diff 运行对抗式审查与 QA
- 统一管理多个 AI 编码工具的项目规则

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: **Make Claude Code, Codex and Antigravity CLI follow your project's rules on every task.**
> L58: - **One source, several tools:** generates for Claude Code, Codex and Antigravity CLI
> L66: Seven universal agents handle every project, shaped by governance written for your repo.

## 星数曲线

```mermaid
xychart-beta
    title "rfxn/rdf 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-12-03 20 → 2027-01-02 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `63fa2e20c7a7` · [字段定义](../../DATASET.md)*
