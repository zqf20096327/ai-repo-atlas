# Dawncoral/wallaby-memory

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Dawncoral/wallaby-memory) · 组织维护 · 中文 README

**给 AI 编码 agent 的文件式长期记忆与项目索引系统**

一条 init 命令为 AI 编码 agent 搭建基于 Markdown 文件的长期记忆：MEMORY.md 存事实与决策、NOW.md 存进行中工作、INDEX.md 作项目地图，每条事实带日期与来源。同时把 Memory MCP server 写入检测到的各客户端项目级配置，附带零依赖治理 CLI 做 doctor 健康检查、每周对账与前提校验。读取端按词匹配而非嵌入，规则靠指令约束、检查事后执行；每仓库信任校验，仅基准套件调用模型。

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

- MEMORY.md/NOW.md/INDEX.md 三文件记忆结构，事实带日期与来源
- 一条命令写入 13+ 客户端的项目级 MCP 配置
- doctor/健康检查/每周对账离线运行，无需 API key
- LongMemEval-S 500 题读取端基准，附原始文件可复现

## 适用场景

- 让编码 agent 跨会话记住项目决策与规则，不再重复交代
- 新会话直接查询历史决策及其来源条目
- 每周自动体检项目根目录杂物与索引漂移

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **AI remembers, you find.** Long-term memory for your coding agent in plain Markdown files, and a map of the project
> L20: - **One server in every client the project uses**: Claude Code, Cursor, VS Code, Codex, Gemini CLI and eight more, 

## 星数曲线

```mermaid
xychart-beta
    title "Dawncoral/wallaby-memory 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-17", "2026-12-30", "2027-01-02"]
    y-axis "stars" 13 --> 18
    line [14, 15, 17, 17]
```

2026-12-12 14 → 2027-01-02 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3360a016c7a8` · [字段定义](../../DATASET.md)*
