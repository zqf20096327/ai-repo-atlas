# tokensafe-dev/tokensafe

⭐ 47 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/tokensafe-dev/tokensafe) · [官网](https://tokensafe.dev) · 组织维护 · 中文 README

**为 AI 编码代理裁剪上下文、拦截密钥泄漏的本地工具**

TokenSafe 是面向 AI 编码代理的本地工具链：通过 MCP 与生命周期钩子接入各代理客户端，提供 SQLite FTS5 代码索引搜索、AST 骨架化裁剪上下文、图像降采样节省 vision token、失败假设台账防循环，以及每次工具调用前的本地密钥/危险命令拦截（TokenSafe Guard）。附带 Sextant 运行时检查与 Review Gatekeeper 合并门禁。以 npm 分发，四项公开工具无需密钥，团队指标与计费走远程端点需许可证密钥，席位定价 $29。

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

- npx 一条命令检测本机代理并注册 MCP、注入规则与钩子
- SQLite FTS5 BM25 代码索引搜索（<1ms）替代终端 grep
- 本地 TokenSafe Guard 在写盘/执行前拦截硬编码密钥与危险命令
- AST 骨架化与转录修剪，声明节省 30–40% 上下文

## 适用场景

- 让编码代理只读目标函数而非整份大文件
- 拦截代理写入的硬编码凭据和 .env 提交
- 统计团队 token 节省量并生成 ROI 报表
- 治理多 IDE 冗余规则文件（ghost tokens）

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L6:  TokenSafe cuts what your agent reads and keeps your keys on your machine. Sextant makes it check the running app be
> L53: The installer detects which agents live on your machine, registers the TokenSafe MCP server, injects project rules,
> L86: Cloud features (team metrics, opt-in cloud distillation, shared team cache, billing) run on the remote endpoint `ht

## 星数曲线

```mermaid
xychart-beta
    title "tokensafe-dev/tokensafe 星数(近 10 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-26", "2026-11-29", "2026-12-08"]
    y-axis "stars" 20 --> 50
    line [22, 39, 41, 43, 44, 46, 47, 48, 47, 47]
```

2026-11-12 22 → 2026-12-08 47（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `e35baa57beee` · [字段定义](../../DATASET.md)*
