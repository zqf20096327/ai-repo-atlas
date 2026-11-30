# uditgoenka/autoresearch

⭐ 6,884 · Shell · MIT · 推送 2026-11-28 · [GitHub](https://github.com/uditgoenka/autoresearch) · [官网](https://udit.co/projects/autoresearch) · 个人维护

**让 Claude Code 等编码代理自主循环改进代码的技能**

一套面向 Claude Code、OpenCode、OpenAI Codex、pi、Muse 的技能/命令集：用户给出目标与机械度量指标，代理进入「修改→验证→保留/回滚」的迭代循环，用 git 作为记忆、TSV 记录结果，失败变更自动回滚。提供 14 个子命令（debug/fix/security/ship/evals 等）、fork 突破平台期机制、以及上下文注入与危险命令拦截的 hook 护栏（hook 完整支持仅限 Claude Code 与 pi）。通过 npm、插件市场或脚本安装。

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

- 修改→验证→保留/回滚的自主迭代循环，git 作为记忆
- 14 个子命令覆盖调试、修复、安全审计、发布等流程
- 平台期时 fork 新上下文分支择优保留的机制
- 默认开启的 hook 护栏：隐私拦截、危险命令拦截、上下文注入

## 适用场景

- 让代理通宵迭代提升测试覆盖率或降低包体积等指标
- 对代码库批量排查 bug 或修复测试/类型/lint 错误
- 发布前做 STRIDE/OWASP 安全审计与回归门槛检查

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **Turn Claude Code, OpenCode, OpenAI Codex, pi, or Muse into a relentless improvement engine.**
> L22: **Supports Claude Code, OpenCode, OpenAI Codex, pi, and Muse for the core skill, bundled runtime, installation, and

## 星数曲线

```mermaid
xychart-beta
    title "uditgoenka/autoresearch 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 6734 --> 6897
    line [6767, 6768, 6771, 6775, 6779, 6781, 6747, 6816, 6826, 6829, 6832, 6834, 6836, 6839, 6844, 6845, 6846, 6849, 6850, 6851, 6852, 6856, 6865, 6871, 6875, 6879, 6884]
```

2026-10-28 6,767 → 2026-11-30 6,884（+117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6d7f3908e9a9` · [字段定义](../../DATASET.md)*
