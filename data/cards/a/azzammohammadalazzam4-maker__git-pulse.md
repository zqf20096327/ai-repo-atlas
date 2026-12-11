# azzammohammadalazzam4-maker/git-pulse

⭐ 6 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/azzammohammadalazzam4-maker/git-pulse) · 个人维护

**面向开发者的 Git 提交历史 AI 摘要与变更日志生成 CLI**

读取 Git 仓库近期提交，由 AI 分类为新增功能、缺陷修复、性能重构、文档杂务等条目，并生成两句式项目动态摘要，输出到终端或写入 CHANGELOG.md。默认经 Gemini API 生成，可通过 --local 改用本地 Ollama 模型实现离线运行；同时提供内置 Web UI 与 JSON API（serve 子命令），可从脚本或面板调用 /api/analyze 分析任意仓库路径。通过 npx 直接运行或 npm 全局安装，需配置 GEMINI_API_KEY 或本地 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将提交历史 AI 分类为四类变更并生成执行摘要
- 默认 Gemini，可切换本地 Ollama 离线运行（提交不出本机）
- 内置 Web UI 与 JSON API，支持脚本与 CI 调用（--quiet）

## 适用场景

- 为仓库生成分类好的 CHANGELOG.md 而不用手写
- 发布前快速了解项目近期变更方向
- 在 CI 或脚本中通过 API 批量分析仓库提交

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L14: `git-pulse` reads your recent commits and turns them into:
> L21: …plus an **Executive Pulse Summary** that captures the momentum of your project in two sentences.
> L62:   my-project · main · 20 commits · gemini:gemini-2.5-flash

## 星数曲线

```mermaid
xychart-beta
    title "azzammohammadalazzam4-maker/git-pulse 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-10 6 → 2026-12-11 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `301d25afbe4a` · [字段定义](../../DATASET.md)*
