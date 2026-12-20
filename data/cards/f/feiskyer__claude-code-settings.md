# feiskyer/claude-code-settings

⭐ 1,700 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/feiskyer/claude-code-settings) · [官网](https://feisky.xyz/claude-code-settings/) · 个人维护 · 中文 README

**为 Claude Code 用户提供技能、子代理与多模型配置模板集**

面向 Claude Code 用户的配置与插件集合：主插件包含 12 个技能（深度调研、GitHub Issue 修复与 PR 审查、Gemini/GPT 图片生成、YouTube 转录、翻译、会话交接等）和 6 个子代理，通过官方 marketplace 插件机制或 npx skills 安装。另提供 10 余套指向不同模型端点（Copilot、LiteLLM、DeepSeek、Vertex 等）的 settings.json 模板及环境维护脚本。部分技能需自行配置 API key 和外部 CLI 依赖。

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

- 12 个技能 + 6 个子代理，经官方 marketplace 一键安装
- 10 余套多模型提供商 settings.json 配置模板
- deep-research 技能实现多 Agent 并行调研并交付文件级报告
- 含配置备份提示、权限模式说明与常见问题排查

## 适用场景

- 给 Claude Code 增加深度调研、图片生成、GitHub 自动化等技能
- 切换或配置多个模型提供商端点
- 端到端修复 GitHub Issue 或多角度审查 PR

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L9: 给 Claude Code 加上深度调研、图片生成、GitHub 自动化等能力，配好多模型切换，开箱即用。
> L35: 主插件包含的完整技能列表：brainstorming、codex-skill、deep-research、github-fix-issue、github-review-pr、gpt-image-skill、grill-me、han
> L278: 配置模板目录 — 为各种模型提供商预配置的 settings.json。

## 星数曲线

```mermaid
xychart-beta
    title "feiskyer/claude-code-settings 星数(近 16 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1681 --> 1701
    line [1682, 1684, 1685, 1687, 1688, 1689, 1688, 1689, 1690, 1693, 1695, 1696, 1698, 1699, 1700, 1700]
```

2026-11-21 1,682 → 2026-12-20 1,700（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `262b05e746a9` · [字段定义](../../DATASET.md)*
