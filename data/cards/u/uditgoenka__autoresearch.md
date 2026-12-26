# uditgoenka/autoresearch

⭐ 6,997 · Shell · MIT · 推送 2026-12-01 · [GitHub](https://github.com/uditgoenka/autoresearch) · [官网](https://udit.co/projects/autoresearch) · 个人维护

**让 Claude Code 等编码代理自主循环改进代码的技能**

一个安装到 Claude Code、OpenCode、OpenAI Codex、pi、Muse 的技能包，实现 修改→验证→保留/回滚 的自动迭代循环：用户给出目标与可机械度量的指标，代理按迭代执行更改，失败更改自动回滚，进度以 TSV 记录并以 git 提交作为记忆。v2.2 提供自然语言目标的编排器与 14 个子命令（调试、修复、安全审计、发布等），v2.1 将单文件技能重构为路由文件加 12 个命令文件以降低每次调用的 token 用量；带 hook 防护（Claude Code 原生 hook、pi 扩展事件）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个子命令：plan/debug/fix/security/ship/scenario/evals 等
- 失败更改自动回滚，git log/diff 作为迭代记忆
- hook 防护：屏蔽敏感文件读取、危险命令、上下文污染
- 循环停滞时 fork 新上下文分支并择优保留

## 适用场景

- 让代理隔夜迭代提升测试覆盖率或压缩产物体积
- 按假设迭代猎取并修复代码库中的 bug
- 上线前跑 STRIDE/OWASP 安全审计
- 发布前做基线 vs 候选的回归门禁

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Turn Claude Code, OpenCode, OpenAI Codex, pi, or Muse into a relentless improvement engine.**
> L25: **Supports Claude Code, OpenCode, OpenAI Codex, pi, and Muse for the core skill, bundled runtime, installation, and
> L44: **Claude Autoresearch generalizes these principles to ANY domain.** Not just ML — code, content, marketing, sales, 

## 星数曲线

```mermaid
xychart-beta
    title "uditgoenka/autoresearch 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 6859 --> 7009
    line [6871, 6875, 6879, 6884, 6888, 6896, 6902, 6906, 6910, 6917, 6921, 6926, 6929, 6942, 6944, 6955, 6960, 6965, 6973, 6976, 6981, 6985, 6986, 6991, 6994, 6997]
```

2026-11-27 6,871 → 2026-12-26 6,997（+126）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2de5c5b9e230` · [字段定义](../../DATASET.md)*
