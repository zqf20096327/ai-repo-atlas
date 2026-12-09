# khasky/awesome-agent-skills

⭐ 48 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/khasky/awesome-agent-skills) · 个人维护

**AI 编码 agent 的技能合集：代码审查、调试、审计等 SKILL.md**

以 Agent Skills 标准（SKILL.md 文件夹）组织的技能集合，覆盖代码审查、测试编写、调试、安全审计、重构、清理 AI 生成代码与文本等类别；支持通过 npx skills CLI 全局安装，或以插件形式装入 Claude Code、Codex、GitHub Copilot CLI、Gemini CLI、Qwen Code、Cursor、Antigravity、Kilo Code 等 agent；部分技能间存在引用依赖，单一安装会断链；四个改写历史/发布类的技能仅在显式点名时运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按代码审查、测试、审计、Git 操作、写作等类别组织的技能清单
- npx skills CLI 一条命令安装到多个 agent，或按 agent 用插件市场安装
- 审计类技能全部只读并以 SHIP/FIX/BLOCK 结论收尾
- CI 在每次 push 时将插件装入 Claude Code、Codex、Copilot CLI 与 Gemini CLI

## 适用场景

- 给 Claude Code 或 Codex 增加代码审查与安全审计技能
- 清理 AI 生成代码中的冗余注释与过度抽象
- 开源前对仓库做泄露审计与隐私审计

## 场景标签

`代码审查` `精选清单` · 领域:编码与开发

## 证据(README 行号)

> L7: Skills for AI coding agents: code review, test writing, design docs, debugging, security audits, refactoring, and cl
> L9: Works with Claude Code, Claude.ai, OpenAI Codex, Gemini CLI, Cursor, GitHub Copilot, opencode, Amp, Windsurf, Antigr

## 星数曲线

```mermaid
xychart-beta
    title "khasky/awesome-agent-skills 星数(近 16 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09"]
    y-axis "stars" 32 --> 49
    line [33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 44, 45, 46, 47, 48, 48]
```

2026-11-10 33 → 2026-12-09 48（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `23cbb7b32c67` · [字段定义](../../DATASET.md)*
