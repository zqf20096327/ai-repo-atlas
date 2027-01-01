# wisdomlayer/wisdom

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/wisdomlayer/wisdom) · [官网](https://wisdomlayer.github.io/wisdom-docs/) · 组织维护

**为编码 agent 的会话建立本地记录并链接到文件变更**

Wisdom 通过 hooks 或扩展记录 Claude Code、Codex CLI 与 Pi 的会话事件到本地守护进程，存入项目 .wisdom/（SQLite、diff、转录副本），并在每次 commit 时于 .git 中将文件变更链接到产生它的请求、推理与命令。用户可在本地 Usage 查看器浏览会话，agent 通过内置 skill 查询记录实现跨工具交接。支持团队模式经由自身 git remote 共享会话，支持搜索、导出 Markdown、CI 检查。数据全部留在本地，仅在用户开启时调用模型写 commit guide。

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

- 将每个文件变更链接到产生它的请求、推理与命令
- 本地 Usage 查看器逐回合浏览 Claude Code、Codex、Pi 会话
- 通过 skill 让任一 agent 读取另一 agent 的会话记录
- commit 在 .git 内保留记录与可选的模型生成 guide

## 适用场景

- 代码评审时回溯某次变更背后的请求与尝试过程
- 让接手的 agent 从上一个 agent 的实际会话记录继续工作
- 团队模式下队友查看彼此 commit 背后的会话

## 场景标签

`代码审查` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: Wisdom records Claude Code, Codex and Pi sessions on your machine and links every file change to the request, the r
> L25:  Claude Code, Codex CLI and Pi send events through hooks or an extension to a local daemon on 127.0.0.1, which save

## 星数曲线

```mermaid
xychart-beta
    title "wisdomlayer/wisdom 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-05", "2027-01-01"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-12-03 35 → 2027-01-01 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `bc56a590c8f5` · [字段定义](../../DATASET.md)*
