# doccker/cc-use-exp

⭐ 1,061 · Shell · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/doccker/cc-use-exp) · 个人维护 · 中文 README

**六款 AI 编码工具共用的规则与技能配置集（已停止更新）**

为 Claude Code、Codex、Cursor、Gemini CLI、Antigravity CLI 与 GitHub Copilot 提供一套共享配置：rules 常驻约束危险操作，skills 按任务加载语言与专项规范（支付回调、时区、租户隔离、N+1 等），commands 提供显式工作流命令。提供 Plugin 安装、会话内安装与 shell 脚本三条安装路径，脚本将配置同步到各工具的用户级目录；内容为中文，部分模板含作者署名，Claude Code 与 Gemini CLI 同步会直接替换用户已有配置且无备份。仓库已声明停止更新。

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

- 一套配置同步到六款 AI 编码工具的用户级入口
- 分层加载：rules 常驻 + skills 按需 + commands 显式调用
- 提供跨平台 skill 单向同步脚本（Claude 为权威源）
- 安装前给出中文语言规则与无备份替换的提示

## 适用场景

- 同时使用多款 AI 编码 CLI/IDE 并想共用同一套规范
- 把团队的编码约定沉淀为可维护的 rules 与 skills
- 降低 AI 修改测试、危险命令、过度重构等操作风险

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: One set of rules, skills and workflows for six AI coding tools
> L19: Shared configuration for Claude Code, Codex, Cursor, Gemini CLI, Antigravity CLI and GitHub Copilot. You keep the t
> L74: - 分层加载（rules 常驻 + skills 按需 + workflow 显式调用），减少常驻上下文负担

## 星数曲线

```mermaid
xychart-beta
    title "doccker/cc-use-exp 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1055 --> 1063
    line [1062, 1061, 1059, 1058, 1059, 1058, 1057, 1058, 1057, 1056, 1057, 1058, 1061, 1061]
```

2026-12-02 1,062 → 2027-01-01 1,061（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9248559a6a47` · [字段定义](../../DATASET.md)*
