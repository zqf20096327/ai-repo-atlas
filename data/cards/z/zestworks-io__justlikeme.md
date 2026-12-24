# zestworks-io/justlikeme

⭐ 5 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/zestworks-io/justlikeme) · 组织维护

**从编码代理会话中提炼重复指令并写入各代理规则文件的工具**

读取本地 Claude Code、Codex、Gemini CLI、Cursor、GitHub Copilot、Cline 等九种代理的会话记录与 GitHub PR 评审评论，统计用户反复重复的指令，生成带原始引文的规则建议，经用户逐条确认后写入 CLAUDE.md、AGENTS.md 与 agent skills。完全本地存储，学习时通过用户已登录的代理 CLI 发送脱敏片段；不改动用户已有文本，可撤销每次写入，并在规则未被代理遵守时标记提醒。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从九种代理会话中自动提炼重复指令为规则建议
- 规则写入各代理自有文件（CLAUDE.md/AGENTS.md/skills），支持 dry-run、apply 与 undo
- 隐私设计：无服务器无遥测，发送前移除密钥/令牌/联系方式
- 被重复提及两次以上的已应用规则标记为 Not followed

## 适用场景

- 把反复向 AI 代理口述的测试、发布、评审标准固化为规则文件
- 多个编码代理并行使用时统一规则来源
- 在收件箱中审核每条建议后再应用到代理配置

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L21: JustLikeMe reads what you have said to Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot, OpenCode, Kilo Code,
> L52: You need **Claude Code**, **Codex** or **Gemini CLI** installed and signed in: learning runs through the one you ch

## 星数曲线

```mermaid
xychart-beta
    title "zestworks-io/justlikeme 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-19", "2026-12-24"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-17 4 → 2026-12-24 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `cfa5aef3176f` · [字段定义](../../DATASET.md)*
