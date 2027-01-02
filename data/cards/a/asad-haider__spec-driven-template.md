# asad-haider/spec-driven-template

⭐ 3 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/asad-haider/spec-driven-template) · 个人维护

**面向 AI 编码代理的规格驱动开发模板仓库**

一个 clone-and-go 的 GitHub 模板：以规格为唯一事实来源，通过十个工作流技能驱动 AI 编码代理完成面试式引导、技术栈调研与决策（写入 ADR）、生成带强制规则的反平庸编码标准与 lint/type/test 配置，再按「规格→实现→验证→提交」的切片循环推进构建。技能存放于 .agents/skills/，依赖 AGENTS.md 与 Agent Skills 通用格式。声明仅在 Claude Code、Codex、OpenCode 三种工具中测试，无升级通道，后续改进需手动拉取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 十个工作流技能覆盖 bootstrap、规格撰写、切片实现、验证与文档同步
- 生成针对所选技术栈的强制编码标准与可运行 lint/test 配置
- 单一技能库 .agents/skills/ 加 AGENTS.md，跨多种编码代理复用
- 提供 adopt-existing-project 技能从现有代码生成基线文档

## 适用场景

- 启动新项目时让 AI 代理按规格逐切片构建
- 把现有项目接入规格驱动的开发流程
- 约束 AI 代理避免范围蔓延、冗余注释和浅层测试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Clone-and-go template that makes AI coding agents build your project spec-first** — it interviews you,
> L26: It is **not** a code generator or a framework. It generates *docs, rules, scaffolding, and config* — the
> L52: |**Harness-portable**|One canonical skill store in `.agents/skills/` plus a root `AGENTS.md`, the shared convention

## 星数曲线

```mermaid
xychart-beta
    title "asad-haider/spec-driven-template 星数(近 2 点)"
    x-axis ["2026-12-14", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `e9fc1145e2cd` · [字段定义](../../DATASET.md)*
