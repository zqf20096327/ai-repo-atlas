# svetlovtech/capsa

⭐ 49 · Go · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/svetlovtech/capsa) · [官网](https://svetlovtech.github.io/capsa/) · 组织维护

**自托管的 AI agent 个人记忆与知识库，经 MCP 供 agent 检索读写**

面向单人或小团队及其 agent 的记忆/知识库服务：知识以 OKF Markdown（带 YAML frontmatter 的类型化 concept）存于用户自运行的单个 PostgreSQL 实例，通过 MCP（Streamable HTTP 或 stdio）暴露检索、读取与版本化写入。检索支持词法与 embeddings 语义两种方式且无模型参与；写入由 agent 自行完成并记录审计。提供 Obsidian 目录导入、63 条规则 linter、审计 feed 与结果字节预算，配套 setup/resume/checkpoint/curate 技能；文件读取不内置 OCR，扫描件仅存储不读文本。以单一 Go 二进制、Docker 镜像与 Linux 包分发。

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

- OKF Markdown 包与数据库字节级可逆互转（import/export）
- 词法 + embeddings 双通道检索，检索路径无模型调用
- 经 MCP（HTTP `/mcp` 或 stdio）提供带版本检查的读写工具
- 配套 agent 技能：setup、resume、checkpoint、curate

## 适用场景

- 让 coding assistant 跨会话记住项目决策并可追溯出处
- 把 Obsidian vault 一次性导入作为 agent 知识库
- 小团队自托管共享的项目记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: **capsa** is a personal memory and knowledge base for AI agents, over one PostgreSQL instance you run yourself: not
> L29: - **One binary, one instance.** OKF Markdown bundles live in one PostgreSQL instance — the concepts, the vectors an

## 星数曲线

```mermaid
xychart-beta
    title "svetlovtech/capsa 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-27"]
    y-axis "stars" 43 --> 51
    line [44, 45, 46, 45, 46, 47, 49, 50, 49, 49]
```

2026-12-04 44 → 2026-12-27 49（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `da0677dce0e3` · [字段定义](../../DATASET.md)*
