# wisdomlayer/wisdom

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/wisdomlayer/wisdom) · [官网](https://wisdom.oqura.xyz) · 个人维护

**为 coding agent 记录会话并把每次代码变更回链到请求与推理的工具**

通过 hooks/extension 把 Claude Code、Codex CLI 和 Pi 的会话事件记录到本地 daemon，存入项目的 .wisdom/（SQLite、diff、转录副本），并在提交时把每个变更链接到产生它的请求、工具调用与推理。开发者可在本地 Usage 查看器中逐轮浏览会话；已接入的 agent 通过内置 skill（glance/open）查询任意 agent 的会话记录，用于代码评审、后续工作与 agent 间交接。支持从 git blame 定位到写入某行代码的会话轮次，提供团队模式（经 git remote 隐藏 refs 分享）与可选模型生成的 commit guide。要求 Node 24+，仅测试过 GitHub 远端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 hooks 记录 Claude Code / Codex / Pi 会话，将 diff 回链到请求与工具调用
- 本地 Usage 查看器逐轮浏览会话，commit 与会话记录互查（glance --commit）
- 为 agent 注入 skill（glance/open），跨 agent 读取彼此会话记录
- 团队模式经 git 隐藏 refs 共享会话，推送前自动脱敏

## 适用场景

- 评审代码时查看每次变更背后的原始请求与 agent 尝试过程
- 让一个 agent 从另一个 agent（如 Codex 读 Claude Code）的上次会话续接工作
- 从 git blame 的某行代码定位到写入它的会话轮次
- 团队内互相查看各自主导的 agent 提交记录

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: Wisdom records Claude Code, Codex and Pi sessions on your machine and links every file change to the request, the r
> L25:  Claude Code, Codex CLI and Pi send events through hooks or an extension to a local daemon on 127.0.0.1, which save
> L103: Wisdom puts a skill in each connected agent that teaches it two moves: `glance` to see a session's turns, and `ope

## 星数曲线

```mermaid
xychart-beta
    title "wisdomlayer/wisdom 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-12-03 35 → 2026-12-09 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d31f8a4fe8e2` · [字段定义](../../DATASET.md)*
