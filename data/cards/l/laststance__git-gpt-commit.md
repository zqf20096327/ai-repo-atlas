# laststance/git-gpt-commit

⭐ 34 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/laststance/git-gpt-commit) · [官网](https://www.npmjs.com/package/@laststance/git-gpt-commit) · 个人维护

**AI 生成 Git 提交信息的命令行扩展（npm 包）**

作为 Git 扩展运行，读取暂存区的 diff 并调用 OpenAI 模型生成提交信息，随后由开发者确认提交。支持模型选择、提交信息语言切换（11 种语言）、conventional commit 前缀开关，并从最近 20 条提交的主题行学习既有风格。lockfile 内容不发送至 OpenAI，仅暂存 lockfile 时返回固定信息且不调用 API。配置持久化于 ~/.git-gpt-commit-config.json，需 Node.js 22.12.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- git gpt commit 基于暂存变更生成提交信息
- git gpt model 选择模型，默认 gpt-6-luna
- git gpt lang 支持 11 种提交信息语言
- lockfile 内容不出站，仅 lockfile 时固定信息且无 API 调用

## 适用场景

- 暂存代码后一键生成符合仓库既有风格的提交信息
- 团队统一 conventional commit 前缀与提交语言

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3:  <code>An AI-powered Git extension</code> that generates commit messages using OpenAI's models,
> L35: git gpt commit // generate commit message with AI

## 星数曲线

```mermaid
xychart-beta
    title "laststance/git-gpt-commit 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-06", "2027-01-02"]
    y-axis "stars" 33 --> 36
    line [35, 34, 34]
```

2026-12-03 35 → 2027-01-02 34（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1c78c945965f` · [字段定义](../../DATASET.md)*
