# tokensafe-dev/tokensafe

⭐ 49 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/tokensafe-dev/tokensafe) · [官网](https://tokensafe.dev) · 组织维护

**为 AI 编码 agent 裁剪上下文、拦截敏感操作、把关代码评审的本地工具**

TokenSafe 是面向 AI 编码 agent 的本地上下文与安全工具：通过 SQLite FTS5 BM25 仓库检索、AST 骨架化裁剪、终端输出清洗、图像降采样等手段减少进入模型上下文的 token；TokenSafe Guard 在工具调用执行前本地拦截硬编码密钥、TLS 绕过与破坏性命令；附带循环守卫、失败假设台账和评审 diff 分流组件。一条 npx 命令可检测本机 agent 并注册 MCP 服务器与钩子。云端功能（团队指标、共享缓存、计费）需 license key，按席位收费（$29/席位）。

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

- SQLite FTS5 BM25 全文代码检索，替代 grep 减少零值 token 消耗
- AST 骨架化将大文件折叠为目标函数签名与 1 跳依赖
- TokenSafe Guard 在工具调用前本地拦截密钥泄漏与危险命令
- 一条 npx 命令为多种 agent 自动注册 MCP 与生命周期钩子

## 适用场景

- 降低编码 agent 的上下文消耗与配额支出
- 防止 agent 将密钥、.env 或危险命令写入仓库
- 只把可能影响生产环境的 diff 交给人评审
- 审计本地 IDE 规则文件与 MCP 工具的 token 开销

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L6:  TokenSafe cuts what your agent reads and keeps your keys on your machine. Sextant makes it check the running app be
> L58: The installer detects which agents live on your machine, registers the TokenSafe MCP server, injects project rules,
> L91: Cloud features (team metrics, shared team cache, billing) run on the remote endpoint `https://api.tokensafe.dev/mcp

## 星数曲线

```mermaid
xychart-beta
    title "tokensafe-dev/tokensafe 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-29", "2026-12-18", "2026-12-19"]
    y-axis "stars" 46 --> 50
    line [47, 48, 47, 48, 49]
```

2026-11-20 47 → 2026-12-19 49（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3c2bfa71af9a` · [字段定义](../../DATASET.md)*
