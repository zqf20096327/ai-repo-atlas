# tokensafe-dev/tokensafe

⭐ 47 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/tokensafe-dev/tokensafe) · [官网](https://tokensafe.dev) · 组织维护

**为 AI 编码代理做上下文裁剪与密钥防护的本地工具集**

TokenSafe 以 MCP 服务器和 CLI 形式接入本地 AI 编码代理，提供三类功能：裁剪代理读取的上下文（AST 骨架化、SQLite BM25 代码索引、终端输出净化、超期转写剪枝）、TokenSafe Guard 在工具调用前本地拦截硬编码密钥/SQL 注入等风险操作，以及 Review Gatekeeper 向人工只推送可能影响生产的 diff。安装器自动检测本机代理并注册 MCP 与生命周期钩子。团队指标、蒸馏等云功能走远程端点，需许可证密钥；四个公共工具可无密钥使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite FTS5 BM25 代码索引搜索（scoped_search，<1ms），替代原始 grep
- AST 骨架化：只保留目标符号与 1 跳依赖的类型契约（expand_ref，可逆折叠）
- 本地 Guard 在执行前拦截硬编码密钥、TLS 绕过、.env 提交等操作
- 自动检测本机代理，一条命令注册 MCP 服务器与钩子，支持 11+ 个编码代理

## 适用场景

- 让 Claude Code/Cursor 等代理在大仓库中只读目标代码片段，节省上下文与配额
- 阻止代理把回退密钥或 .env 文件写入磁盘与暂存区
- 压缩终端测试输出与截图，避免长转写撑爆上下文窗口
- 用 tokensafe panel 在本机查看各项目节省指标与运行时状态

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6:  TokenSafe cuts what your agent reads and keeps your keys on your machine. Sextant makes it check the running app be
> L53: The installer detects which agents live on your machine, registers the TokenSafe MCP server, injects project rules,
> L62: |Agent|Integration|

## 星数曲线

```mermaid
xychart-beta
    title "tokensafe-dev/tokensafe 星数(近 10 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-26", "2026-11-29", "2026-12-06"]
    y-axis "stars" 20 --> 50
    line [22, 39, 41, 43, 44, 46, 47, 48, 47, 47]
```

2026-11-12 22 → 2026-12-06 47（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `09ca652bf68f` · [字段定义](../../DATASET.md)*
