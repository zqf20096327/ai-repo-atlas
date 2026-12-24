# Kaiz3n-M/hippo

⭐ 3 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Kaiz3n-M/hippo) · 个人维护

**为 AI 编码代理提供本地长期记忆的 MCP 服务**

hippo 是一个运行在本机的长期记忆层，通过 MCP 为 Claude Code、Codex、Gemini CLI 等编码代理保存与召回事实。记忆以短行形式存入本地 SQLite，默认不调用 LLM、不上传云端；用两个本地小模型（静态嵌入 + 22M 参数分类器重排）做检索，无匹配时返回 no memory。通过 hooks 在每次提示前注入相关记忆，提供 remember/recall/forget/list 四个 MCP 工具、本地可视化 UI、记忆整理命令，以及基于 git 的团队共享。支持 macOS/Linux/Windows 安装，需约 150 MB 磁盘、无 GPU 要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 提供 remember/recall/forget/list 四个工具，任意 MCP 客户端可用
- hooks 实现每次提示自动注入相关记忆，默认无 LLM 调用
- 基于 git 的团队记忆共享（JSON Lines 文件，无服务器）
- hippo ui 本地页面查看、编辑记忆及关联图谱

## 适用场景

- 让编码代理跨会话记住个人偏好与项目决策
- 团队通过 git 共享部署流程等项目记忆
- 本地离线环境下为代理增加记忆能力

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Local long-term memory for AI coding agents.
> L6:  Runs on your machine, on the CPU · no LLM calls by default · nothing sent to the cloud · speaks MCP
> L217: (about 100 tokens) asking it to call `recall`. Any other MCP client works too,

## 星数曲线

```mermaid
xychart-beta
    title "Kaiz3n-M/hippo 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d82bdd6054df` · [字段定义](../../DATASET.md)*
