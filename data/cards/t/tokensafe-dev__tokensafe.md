# tokensafe-dev/tokensafe

⭐ 47 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/tokensafe-dev/tokensafe) · [官网](https://tokensafe.dev) · 组织维护

**本地工具：为 AI 编码代理裁剪上下文、守卫密钥与拦截合并**

TokenSafe 是面向 AI 编码代理的本地工具套件，包含三个组件：裁剪代理读取内容的上下文优化器、检查运行应用的 Sextant、把关合并的 Review Gatekeeper。安装时检测本机代理并注册 MCP 服务器、注入规则与生命周期钩子；核心机制包括 SQLite FTS5 BM25 代码索引、AST 骨架化裁剪、本地密钥/SQL 注入拦截 Guard、循环守卫与镜像图片降采样。本地工具无需密钥即可使用四个公开工具，云功能（团队指标、缓存、计费）需许可证密钥。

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

- 一条命令为 Cursor、Claude Code、Codex 等代理注册 MCP 服务器与钩子
- SQLite FTS5 BM25 代码搜索替代终端 grep，减少 token 消耗
- 本地 Guard 在写入/执行前拦截硬编码密钥、TLS 绕过与 SQL 注入
- AST 骨架化仅保留目标符号与 1 跳依赖，附可逆哈希锚点

## 适用场景

- 让编码代理只读取目标函数而非整仓文件以节省配额
- 阻止代理把 .env 或硬编码凭证提交进 git
- 统计团队上下文节省量与每席位 ROI

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L6:  TokenSafe cuts what your agent reads and keeps your keys on your machine. Sextant makes it check the running app be
> L44: Connect TokenSafe to the AI coding agents on your workstation in one command:
> L53: The installer detects which agents live on your machine, registers the TokenSafe MCP server, injects project rules,

## 星数曲线

```mermaid
xychart-beta
    title "tokensafe-dev/tokensafe 星数(近 10 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-26", "2026-11-29", "2026-12-10"]
    y-axis "stars" 20 --> 50
    line [22, 39, 41, 43, 44, 46, 47, 48, 47, 47]
```

2026-11-12 22 → 2026-12-10 47（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `54c0724c3d38` · [字段定义](../../DATASET.md)*
