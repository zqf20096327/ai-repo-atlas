# mthines/lorekit

⭐ 26 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/mthines/lorekit) · [官网](https://lorekit.io) · 个人维护

**为 AI 编码 agent 提供本地/远程持久化记忆的 MCP 工具**

LoreKit 是面向编码 agent 的持久化记忆层：通过生命周期钩子监测会话中的失败与重复操作，让 agent 写下经验教训（markdown 文件），按 branch/repo/project/global 作用域存储，错误发生时检索并注入最多三条匹配教训；按复现次数提升为规则，按实际使用率归档不常用条目。检索确定性、推理留给模型。安装器接入 MCP 服务器与三个伴生技能，支持完全离线本地模式或托管/自托管团队共享。MIT 许可，可自托管到自有 Supabase 与 Vercel。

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

- 生命周期钩子监测失败并促使 agent 写入教训，错误时注入最多三条匹配教训
- 教训按 branch::/repo::/project::/global 四级作用域存储，markdown 文件可 grep/diff/commit
- 按打开率与复现次数做提升与归档，Insights 估算 token 成本
- 支持 Claude Code 插件、Cursor 规则+钩子、任意 MCP 客户端及 CI 只读 token

## 适用场景

- 让编码 agent 记住踩过的坑，避免团队成员反复遇到同样错误
- 跨机器、跨工具共享同一套 agent 经验教训
- 本地离线模式管理个人项目的 agent 记忆
- 从代码评审评论中筛选候选教训沉淀为规则

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: Works with **Claude Code** and **Cursor**, Codex (experimental), and any MCP
> L30: LoreKit makes retrieval deterministic and leaves reasoning to the model.
> L179: All integrations share one zero-dependency hook engine; each host only gets a

## 星数曲线

```mermaid
xychart-beta
    title "mthines/lorekit 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-10", "2026-12-24"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-25 25 → 2026-12-24 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0881aa2c23da` · [字段定义](../../DATASET.md)*
