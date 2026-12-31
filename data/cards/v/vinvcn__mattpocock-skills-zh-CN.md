# vinvcn/mattpocock-skills-zh-CN

⭐ 7,102 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/vinvcn/mattpocock-skills-zh-CN) · [官网](https://skills.sh/vinvcn/mattpocock-skills-zh-CN) · 个人维护 · 中文 README

**为中文开发者本地化的 coding agent 技能包（Claude/Codex/DSH）**

Matt Pocock `mattpocock/skills` 的第三方简体中文本地化仓库：把一组面向软件工程实践的 agent skills（grilling 访谈、TDD、bug 诊断、架构扫描、spec/ticket 编排等）翻译为中文，保留目录名、命令与代码块不动，按内容刷新方式定期同步上游，翻译由 Codex 执行、人工审核后经 PR 合入。支持通过 skills.sh（npx）、Claude Code/Codex/GitHub Copilot 插件市场、Gemini CLI、WorkBuddy 手动导入及 DeepSeek Harness（dsh）插件方式安装，dsh 路线额外提供 `/zh-<name>` 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多客户端安装：skills.sh、Claude Code、Codex、Copilot、Gemini CLI、WorkBuddy、DSH 插件
- skill-guided content localization：仅译自然语言，保留命令、路径与标识符
- 翻译由 Codex 执行，人工审核每次更新后经 PR 合入
- DSH 插件路线提供上游没有的 /zh-<name> 调用方式

## 适用场景

- 让中文母语开发者在 coding agent 中使用中文说明的工程技能
- 用 grilling/TDD/诊断等技能约束 agent 的开发工作流
- 跟踪上游 skills 更新并获得人工审核的中文翻译

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: Matt Pocock 的 `mattpocock/skills`：第三方简体中文本地化，非官方仓库。这些 agent skills 是他每天用于真实工程工作的，不是 vibe coding：小、易改、可组合，适用于任何模型。
> L7: 本仓库**定期同步上游**，并额外支持 DeepSeek Harness（dsh）插件安装，安装后以 `/zh-<name>` 调用任意技能（上游没有的能力，详见 `dsh-plugin/README.md`）。

## 星数曲线

```mermaid
xychart-beta
    title "vinvcn/mattpocock-skills-zh-CN 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 6122 --> 7191
    line [6211, 6245, 6274, 6302, 6322, 6339, 6357, 6396, 6444, 6463, 6491, 6501, 6546, 6599, 6633, 6699, 6727, 6748, 6770, 6802, 6823, 6844, 6880, 6905, 6931, 6947, 7102]
```

2026-12-01 6,211 → 2026-12-31 7,102（+891）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7059b9e175ab` · [字段定义](../../DATASET.md)*
