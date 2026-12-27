# lee259/oh-my-claudian

⭐ 22 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lee259/oh-my-claudian) · [官网](https://community.obsidian.md/plugins/oh-my-claudian) · 个人维护 · 中文 README

**在 Obsidian 中统一运行 10 个本地 CLI 编码代理的插件**

Obsidian 插件，将 Claude Code、Codex 等 10 个本地 CLI 编码代理接入同一个工作区：用 @ 提及笔记作为上下文，在回复中跟踪工具调用、对文件 diff 与引用做批注审核，并把回复保存为带链接的 Markdown 笔记。提供代理间交接、分支/回退会话、子代理任务抽屉、离线安装的 Obsidian 官方技能与原生库工具。要求 Obsidian 桌面版 1.7.2+ 且本机已安装至少一个受支持的 CLI 代理；无遥测，数据直连用户选择的提供方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在单一 Obsidian 工作区内运行 10 个本地 CLI 编码代理
- @ 提及笔记注入上下文，回复中跟踪工具调用并对 diff 做批注审核
- 代理间交接：可编辑摘要与笔记链接转入另一代理的新草稿
- 分支/回退会话、子代理抽屉与离线 Obsidian 技能安装

## 适用场景

- 在笔记库中直接让编码代理读写和修改笔记
- 审核代理对文件的修改 diff 后再放行
- 把一个代理的对话交接给另一个代理继续
- 本地优先、不经云中转地使用已有 CLI 订阅

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L9: **Run 10 local CLI coding agents inside one local-first Obsidian workspace.**
> L55: ## Supported providers
> L76: Requires **Obsidian desktop 1.7.2+** and at least one supported CLI agent. Free and MIT-licensed, with a UI in 10 l

## 星数曲线

```mermaid
xychart-beta
    title "lee259/oh-my-claudian 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-15", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 22, 22]
```

2026-11-28 20 → 2026-12-27 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `48d9068d4980` · [字段定义](../../DATASET.md)*
