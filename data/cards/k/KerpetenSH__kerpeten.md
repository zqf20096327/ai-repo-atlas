# KerpetenSH/kerpeten

⭐ 10 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/KerpetenSH/kerpeten) · 组织维护

**终端里的 AI 代码审查 CLI：双模型互相质证减少误报**

Kerpeten 是命令行代码审查工具：读取当前分支相对基线的 diff，由一个 reviewer 模型查找缺陷，再由 judge 模型对每条发现单独质证（verified/unverified/refuted），评分 0-100 后决定输出为行内评论、摘要或忽略。模型可读仓库文件但只读，不能改文件或执行命令；reviewer 与 judge 可用不同模型，支持 AGENTS.md/CLAUDE.md 自定义规则。当前仅在本机运行并打印结果，GitHub PR 评论可写，GitLab MR 尚未支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- reviewer 查找、judge 质证的双模型流程，被驳倒的发现得 0 分
- 模型只读访问仓库，不能修改文件或执行命令
- 支持 Anthropic/OpenAI/OpenRouter 或 ChatGPT 计划登录，可配不同 base_url
- 评审 GitHub PR 时可写行内评论与摘要评论，重复运行不重复评论

## 适用场景

- 提交前在终端审查自己分支的改动
- 对 GitHub pull request 自动写行内审查评论
- 按 AGENTS.md/CLAUDE.md 中的团队规则检查违规

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: Kerpeten reads the change on your branch and lets a reviewer model look for defects in it. Then a judge model takes
> L14: - **Your models.** Anthropic, OpenAI, OpenRouter, or your ChatGPT plan instead of an API key. The reviewer and the 
> L18: > **Status:** Kerpeten is at an early stage. Today it reviews on your machine and prints the findings. It does not 

## 星数曲线

```mermaid
xychart-beta
    title "KerpetenSH/kerpeten 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-15", "2026-12-30", "2026-12-31"]
    y-axis "stars" 6 --> 11
    line [7, 8, 9, 10, 10]
```

2026-12-02 7 → 2026-12-31 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `84e58d2d3f8f` · [字段定义](../../DATASET.md)*
