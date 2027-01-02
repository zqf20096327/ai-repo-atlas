# uditgoenka/autoresearch

⭐ 7,026 · Shell · MIT · 推送 2026-12-30 · [GitHub](https://github.com/uditgoenka/autoresearch) · [官网](https://udit.co/projects/autoresearch) · 个人维护

**为 Claude Code 等编程 Agent 提供目标驱动的自主迭代循环技能**

以 Skill/插件形式为 Claude Code、OpenCode、OpenAI Codex、pi、Muse 提供「修改→验证→保留/回滚」的自主迭代循环：用户给出目标与可机械衡量的指标，Agent 循环执行改动并用 git 提交做记忆、失败自动回退，进度以 TSV 记录。含 14 个子命令（调试、修复、安全审计、发布、回归门禁等）与一个自主编排器。钩子守卫（隐私文件屏蔽、危险命令拦截、上下文注入）仅在 Claude Code 与 pi 上提供，README 明确其不是安全沙箱。通过 npx、插件市场、手动复制或安装脚本安装。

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

- 8 条迭代规则：原子改动、独立验收指标、失败自动回滚、git 作为记忆
- v2.2.0 编排器：自然语言目标自动分类并循环执行至谓词满足
- 14 个子命令覆盖调试/修复/安全审计/发布/回归验证等场景
- hook 守卫（隐私屏蔽、危险命令拦截、迭代上下文注入）默认开启

## 适用场景

- 给一个量化指标让 Agent 过夜自动迭代改进
- 对代码库跑 STRIDE/OWASP 安全审计并红队测试
- 修完所有测试/类型/lint 报错再验证无回归
- 在模糊目标上先探查需求再自动规划执行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Turn Claude Code, OpenCode, OpenAI Codex, pi, or Muse into a relentless improvement engine.**
> L25: **Supports Claude Code, OpenCode, OpenAI Codex, pi, and Muse for the core skill, bundled runtime, installation, and

## 星数曲线

```mermaid
xychart-beta
    title "uditgoenka/autoresearch 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6890 --> 7038
    line [6902, 6906, 6910, 6917, 6921, 6926, 6929, 6942, 6944, 6955, 6960, 6965, 6973, 6976, 6981, 6985, 6986, 6991, 6994, 6997, 7001, 7003, 7020, 7024, 7026, 7026]
```

2026-12-04 6,902 → 2027-01-02 7,026（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `63ef0f267eee` · [字段定义](../../DATASET.md)*
