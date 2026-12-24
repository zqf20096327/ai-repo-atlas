# Joelorbit/code-review

⭐ 4 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Joelorbit/code-review) · 个人维护

**GitHub PR 与终端的 AI 代码审查器：行级评论与合并门禁**

以 GitHub Action 形式在用户自己的仓库内运行的 AI 代码审查工具，同时在终端提供 push 前的本地审查命令。每次 PR 生成 walkthrough 评论、按行评论、一键 Commit suggestion，并根据 blocker 数量给出 approve 或 request changes 的结论性判定以控制合并。规则文件 `.github/code-review.md` 从 base 分支读取以防被 PR 改写，支持 `/ask`、`/review` 等聊天命令，后端可选 Gemini、Groq 或 Claude。fork PR 无法运行，免费额度有每日限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub Action 与终端 CLI 两种运行方式，exit code 可作为 CI 门禁
- 行级评论附带一键 Commit suggestion，blocker 阻塞合并
- 规则文件从 base 分支读取，PR 无法放松判定规则
- 支持 /ask、/review 等聊天命令与跟进复查

## 适用场景

- 独自开发时让每个 PR 都获得机器初审
- 小团队用机器人承担首轮审查，人力专注设计问题
- 在规则文件中固化团队规范并强制阻塞不合规合并
- push 前在本地或 git hook 中先跑一遍审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: A free AI code reviewer for GitHub pull requests and for your terminal, in the spirit of CodeRabbit. It reviews like
> L65: The same reviewer works on your machine with Node.js 24 or newer. It reviews everything on your branch since the ba

## 星数曲线

```mermaid
xychart-beta
    title "Joelorbit/code-review 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-18 4 → 2026-12-24 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8f41dc3b8f81` · [字段定义](../../DATASET.md)*
