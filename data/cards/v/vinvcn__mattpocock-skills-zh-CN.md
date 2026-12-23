# vinvcn/mattpocock-skills-zh-CN

⭐ 6,823 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/vinvcn/mattpocock-skills-zh-CN) · [官网](https://skills.sh/vinvcn/mattpocock-skills-zh-CN) · 个人维护 · 中文 README

**Matt Pocock 工程技能包的简体中文本地化仓库，供中文开发者安装到 coding agents**

对上游 mattpocock/skills 的第三方简体中文翻译仓库：翻译自然语言说明，保留目录名、命令、代码块与标识符以维持运行行为；由 Codex 执行翻译、人工审核后经 PR 合入，定期同步上游。通过 npx skills.sh、Claude/Codex/Copilot plugin marketplace、Gemini CLI 或 dsh 插件方式安装到各类 coding agent，安装后运行 setup 技能配置 issue tracker、labels 与 docs 目录。包含 engineering 与 productivity 两类 user-invoked/model-invoked 技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人工审核每次同步更新，定期跟随上游
- 额外支持 DeepSeek Harness（dsh）插件，以 /zh-<name> 调用技能
- 覆盖 Claude Code、Codex、GitHub Copilot、Gemini CLI 等多种安装途径
- 翻译保留命令、代码块与标识符，不破坏安装运行行为

## 适用场景

- 在 Claude Code/Codex 等 agent 中以中文说明使用工程技能包
- 为中文交互习惯的模型减少中英混杂 prompt 的歧义
- 跟踪上游技能更新并获得人工审核的中文同步

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: Matt Pocock 的 `mattpocock/skills`：第三方简体中文本地化，非官方仓库。这些 agent skills 是他每天用于真实工程工作的，不是 vibe coding：小、易改、可组合，适用于任何模型。
> L7: 本仓库**定期同步上游**，并额外支持 DeepSeek Harness（dsh）插件安装，安装后以 `/zh-<name>` 调用任意技能（上游没有的能力，详见 `dsh-plugin/README.md`）。
> L44: 翻译策略是 **skill-guided content localization**：把上游 `mattpocock/skills` 当作英文内容来源，只翻译自然语言说明，保留目录名、skill name、frontmatter

## 星数曲线

```mermaid
xychart-beta
    title "vinvcn/mattpocock-skills-zh-CN 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 5948 --> 6902
    line [6027, 6060, 6118, 6151, 6175, 6189, 6211, 6245, 6274, 6302, 6322, 6339, 6357, 6396, 6444, 6463, 6491, 6501, 6546, 6599, 6633, 6699, 6727, 6748, 6770, 6802, 6823]
```

2026-11-24 6,027 → 2026-12-23 6,823（+796）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `dcfef2320f3e` · [字段定义](../../DATASET.md)*
