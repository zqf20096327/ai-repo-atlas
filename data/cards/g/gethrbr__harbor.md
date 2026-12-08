# gethrbr/harbor

⭐ 75 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/gethrbr/harbor) · [官网](https://gethrbr.com) · 组织维护

**为 AI 编码代理提供本地记忆与护栏的工具**

Harbor 在本地运行（仅监听 127.0.0.1），为 Claude Code、Codex、Cursor、GitHub Copilot 等编码代理提供规则记忆与护栏：将代理会话中沉淀的经验转为规则，通过 hooks 在每次提示前按语义（内置 all-MiniLM-L6-v2 本地嵌入模型）加关键词混合检索，只注入超过相似度阈值的规则；会话结束时询问代理记录新学内容，由用户审核后入库。护栏在 shell 命令、文件写入或 MCP 调用执行前以 observe/hold/block 三种模式拦截。内置 Postgres，无需 AI API key，提供 Docker 运行方式与 npm 全局安装。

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

- 提示前检索注入规则，相似度不达标则不发送
- 本地嵌入模型检索，无需 AI API key，无遥测
- 护栏在工具调用前拦截，支持 observe/hold/block 三模式
- 自动连接检测到的代理，通过 hooks 与 MCP server 接入

## 适用场景

- 让代理记住仓库约定（包管理器、端口、迁移规则）避免重复犯错
- 在危险 shell 命令或 MCP 调用执行前进行拦截审批
- 统一管理多个编码代理共享的规则库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Memory and guardrails for your AI coding agents, running on your own computer.
> L32: - **Runs on your computer.** The app, its database and its search model run locally and listen on
> L56: 3. connects every coding agent it finds (hooks and an MCP server),

## 星数曲线

```mermaid
xychart-beta
    title "gethrbr/harbor 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3 --> 34
    line [5, 9, 12, 32, 32]
```

2026-12-04 5 → 2026-12-08 32（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d20e12da1cdb` · [字段定义](../../DATASET.md)*
