# bingooyong/repo-wiki-agent

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/bingooyong/repo-wiki-agent) · 个人维护 · 中文 README

**为任意代码仓库本地生成带引用与质量门禁的 Wiki 文档**

以 Python CLI 形式提供的本地仓库 Wiki 文档生成器：读取仓库建立 SQLite/FTS 索引，调用 LLM 生成结构化文档，含基于 git diff 的页面级增量更新，以及 13 项 strict verify 质量门禁（prose 密度、引用、Mermaid 图、stale commit 等），通过 release-publish 发布稳定版本供 VS Code/Cursor 侧边栏扩展浏览，点击引用可跳转到源文件行号。输出隔离写入 .repo-agent-eval/ 不污染目标仓库。LLM 需自备 API key，默认 provider=openai、model=gpt-4o-mini。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 项质量门禁（HARD/SOFT）决定候选能否发布为 READY release
- 基于 git diff 的页面级失效与选择性增量更新
- 语义索引默认落本地 vectors.json，Chroma 为可选依赖
- 提供 Codex skills 插件（generate/maintain/verify 技能）与 VS Code/Cursor 侧边栏扩展

## 适用场景

- 为新接手的代码仓库生成结构化 Wiki 文档
- 代码变更后只重新生成受影响页面并保持引用可溯
- 在 CI 中用 repo-wiki verify 做文档质量校验

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **Local-first repository wiki generator** — generate structured Wiki documentation for any project without a `.qoder
> L14: - **Qoder-like output** — provides isolated generation, a release manifest, and configurable strict quality gates
> L53: Without a YAML file, the defaults are `provider=openai` and `model=gpt-4o-mini`. To use Anthropic, explicitly set `

## 星数曲线

```mermaid
xychart-beta
    title "bingooyong/repo-wiki-agent 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-19", "2027-01-01"]
    y-axis "stars" 13 --> 16
    line [15, 14, 14]
```

2026-12-03 15 → 2027-01-01 14（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `e6dc90a8ae9b` · [字段定义](../../DATASET.md)*
