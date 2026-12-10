# wisdomlayer/wisdom

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/wisdomlayer/wisdom) · [官网](https://wisdom.oqura.xyz) · 组织维护

**为编码 agent 记录会话并把文件变更链接到请求的工具**

本地运行的记录层：通过 hooks/扩展捕获 Claude Code、Codex CLI 和 Pi 的会话事件，存入项目 .wisdom/ 目录（SQLite、diff、transcript 副本），daemon 不在线时不阻塞 agent。每次提交在 .git 中留下变更与产生它的请求、工具调用步骤的链接；提供 Usage 本地查看器逐轮浏览、跨 agent 读取会话的 skill、团队模式（经 git remote 隐藏 refs 共享）以及 CI 检查。需 Node 24+，npm 全局安装。目前仅在 GitHub 上测试过团队流程。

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

- 通过 hooks/扩展记录 Claude Code、Codex CLI、Pi 会话并存本地 SQLite
- 提交与产生它的请求、工具调用、diff 双向链接（git blame→会话轮）
- skill 让任一 agent 读取其他 agent 的会话记录
- 团队模式经 git remote 隐藏 refs 共享会话，推送前自动脱敏

## 适用场景

- 代码评审时查看某个提交背后的 agent 请求与执行步骤
- 把上一个 agent 会话交接给另一个 agent 继续工作
- 团队模式下互相查看各自动 agent 的提交依据
- 用 Markdown 导出会话写进 PR 或 issue

## 场景标签

 · 领域:开发工具/Agent 会话记录

## 证据(README 行号)

> L10: Wisdom records Claude Code, Codex and Pi sessions on your machine and links every file change to the request, the r
> L25:  Claude Code, Codex CLI and Pi send events through hooks or an extension to a local daemon on 127.0.0.1, which save
> L104: Wisdom puts a skill in each connected agent that teaches it two moves: `glance` to see a session's turns, and `ope

## 星数曲线

```mermaid
xychart-beta
    title "wisdomlayer/wisdom 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-12-03 35 → 2026-12-10 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `02ea9cc52801` · [字段定义](../../DATASET.md)*
