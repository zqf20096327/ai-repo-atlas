# baalimago/clai

⭐ 154 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/baalimago/clai) · 个人维护

**给终端重度用户的类 unix 命令行 LLM agent 工具**

clai 是一个 Go 编写的命令行 agentic harness，定位为'batteries not included'，面向希望完全掌控 agent 用法的终端用户或 SDK 使用者。机制上支持 shell 上下文注入系统提示、按动词（strong/fast/cheap）解析模型回退列表、-loop 迭代至 -check 验证通过、-response-format 结构化 JSON 输出、MCP 客户端接入、图片双向输入输出、git 式配置与对话同步、管道式 unix 数据流。安装提供 setup.sh 脚本或 go install，man 页内置文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按动词回退的多模型解析，跨机器运行同一 profile
- -loop 配合 -check 的迭代验证机制
- MCP 服务器客户端支持与 .agents/skills 技能导入
- 管道输入输出与 -reply-only 的 stdout/stderr 分离

## 适用场景

- 在终端管道中调用并验证 LLM 输出
- 通过 profile 自定义工作流并跨机器同步配置
- 接入 MCP 服务器扩展 agent 能力
- 以 SDK 方式嵌入自己的 agentic 流程

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10:  <code>clai</code> ( /klaɪ/ , like "cli" in " cli mate") is a unix-like command line agentic harness, batteries not
> L55: - **Unix-like** - Clai follows the unix philosophy and works with data piped in and out.

## 星数曲线

```mermaid
xychart-beta
    title "baalimago/clai 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-09", "2026-12-28"]
    y-axis "stars" 152 --> 155
    line [153, 154, 154]
```

2026-11-29 153 → 2026-12-28 154（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9283e02058d5` · [字段定义](../../DATASET.md)*
