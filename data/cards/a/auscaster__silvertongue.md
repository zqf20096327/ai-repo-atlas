# auscaster/silvertongue

⭐ 112 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/auscaster/silvertongue) · [官网](https://silvertongue.dev) · 个人维护

**为 agent 与 PR 提供 65+ 名人文风的改写目录与代码评审 Action**

 Silvertongue 是一个名人文风（voice）目录与配套工具集：每个 voice 是一个研究自本人公开文字的 VOICE.md/profile.json 文件，按 VOICE.md v0 格式定义九个部分（视角、句式、语感、禁区、示例等）。使用途径包括：GitHub Action 对 PR 做代码评审（由 Claude Code / Codex 原生评审产出 findings，再套用文风，评审失败不会变成 approval）、MCP 服务、Claude Code/Codex 插件、Gemini CLI 扩展、浏览器扩展。运行依赖 Claude Pro/Max 计划或 Anthropic/OpenAI/Gemini API key。代码 Apache-2.0，profiles 内容 CC BY 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 voice 为基于来源链接研究的 VOICE.md + profile.json 文件，含盲测验证状态
- GitHub Action 代码评审：Claude Code/Codex 产出真实 findings，文风只改表述不增删 bug
- 同一 VOICE.md 可用于 agent、浏览器、PR、任意 workflow
- 提供 MCP 端点与 Claude Code/Codex/Gemini CLI 安装方式

## 适用场景

- 给 PR 评审评论套用名人文风让团队更愿意读
- 让 agent/聊天工具用指定名人风格改写文案并保留事实与数字
- 社区贡献新文风并跑 verify 校验后合并进目录

## 场景标签

`代码审查` `AI 写作` · 领域:编码与开发

## 证据(README 行号)

> L21: Silvertongue: Roast Your Sloppy PRs is a GitHub Action for AI code review, and the review itself is real. Claude Co
> L97: Founders and builders, creators, stars, comedians, famous characters, essayists, classic writers and politicians, a

## 星数曲线

```mermaid
xychart-beta
    title "auscaster/silvertongue 星数(近 9 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-19", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09"]
    y-axis "stars" 100 --> 116
    line [101, 114, 115, 114, 113, 114, 113, 112, 112]
```

2026-11-11 101 → 2026-12-09 112（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `83f33fcb24cf` · [字段定义](../../DATASET.md)*
