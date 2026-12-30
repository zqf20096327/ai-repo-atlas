# svetlovtech/capsa

⭐ 49 · Go · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/svetlovtech/capsa) · [官网](https://svetlovtech.github.io/capsa/) · 个人维护

**自托管 AI agent 个人记忆与知识库，经 MCP 提供**

面向个人或小团队的 AI agent 记忆与知识库：数据以 OKF Markdown 概念存储在用户自运行的 PostgreSQL 实例中，通过 MCP（Streamable HTTP 或 stdio）供 agent 按语义与关键词检索、读取、写入。检索仅含一次 embeddings 调用与排序，无模型参与推理；文件读取用格式读取器而非模型，OCR 由操作者自备。提供版本检查写入、64 条规则的 linter、审计 feed 与结果字节上限。安装方式含安装脚本、Docker Compose、go install、Linux 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语义与关键词双路检索，检索路径无 LLM 参与
- OKF Markdown bundle 导入导出字节级一致，Obsidian vault 可整包导入
- MCP 接入（Streamable HTTP 与 stdio），capsa init 可为 claude/opencode/codex 客户端写入配置
- 类型化概念与 64 条 linter 规则、memory_changes 审计 feed

## 适用场景

- 让 AI agent 跨会话保存并检索项目决策
- 将 Obsidian vault 导入为 agent 可检索的知识库
- 小团队自托管本地数据不出机器的记忆服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: **capsa** is a personal memory and knowledge base for AI agents, over one PostgreSQL instance you run yourself: not
> L29: - **One binary, one instance.** OKF Markdown bundles live in one PostgreSQL instance — the concepts, the vectors an
> L32: An agent's first steps are in the skills under `skills/`. `capsa-setup` installs capsa. `capsa-resume` says where t

## 星数曲线

```mermaid
xychart-beta
    title "svetlovtech/capsa 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-30"]
    y-axis "stars" 43 --> 51
    line [44, 45, 46, 45, 46, 47, 49, 50, 49, 49]
```

2026-12-04 44 → 2026-12-30 49（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `a00259517c41` · [字段定义](../../DATASET.md)*
