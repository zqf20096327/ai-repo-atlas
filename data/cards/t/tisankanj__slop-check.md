# tisankanj/slop-check

⭐ 11 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tisankanj/slop-check) · [官网](https://www.npmjs.com/package/@tisankan/slop-check) · 个人维护

**检查 git diff 中 AI 生成代码残留物的零依赖 Linter**

slop-check 是一个零依赖、无需 API key 的 Linter，只读取 git diff 新增行，标记被吞掉的错误、占位代码、调试日志、叙事性注释等 AI 生成代码的残留物，并给出单一的 slop score（每 100 行新增代码的扣分，封顶 100）。提供 CLI（npx 直接运行）、GitHub Action（PR 报告、行内注释、可按分数门禁）与 pre-commit 钩子三种运行方式，支持 30 余种语言与文件类型，通过 .slopcheckrc.json 配置规则与忽略模式。规则经 4 个人写代码仓库校准以降低误报，不判断代码是否由 AI 编写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 条规则（empty-catch、placeholder-code、debug-leftover 等）按 high/medium/low 加权打分
- 三种运行方式：CLI、GitHub Action（含 Marketplace）、pre-commit/pre-commit framework 钩子
- 覆盖 //、#、-- 注释风格共 30 余种语言及 Markdown 文本
- 本机运行无网络调用，GitHub Action 仅调用 GitHub API

## 适用场景

- AI 编码会话结束后检查 diff 中的残留物再提交
- 在 CI 中按 slop score 门禁拉取请求
- 通过 pre-commit 钩子阻止超标代码入库
- 给 README 加仓库 slop score 徽章

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L13: slop-check is a free, zero-dependency linter for the leftovers of AI-generated
> L20: Run it as a command line tool, a GitHub Action or a pre-commit hook. It works the
> L277: ESLint checks JavaScript and TypeScript files for style and correctness.

## 星数曲线

```mermaid
xychart-beta
    title "tisankanj/slop-check 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 12
    line [3, 4, 5, 6, 7, 9, 11, 11]
```

2026-12-10 3 → 2027-01-02 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `6c6441c5941a` · [字段定义](../../DATASET.md)*
