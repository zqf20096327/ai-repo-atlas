# edouard-claude/snip

⭐ 499 · Go · MIT · 推送 2026-12-02 · [GitHub](https://github.com/edouard-claude/snip) · [官网](https://edouard-claude.github.io/snip/) · 个人维护

**为 AI 编码助手过滤 shell 输出的 CLI 代理，降低 token 消耗**

以 CLI 代理形式运行在 AI 编码工具与 shell 之间，通过声明式 YAML 管道过滤命令输出后再送入模型上下文。内置 132 个过滤器覆盖 git、go、cargo、npm、docker、kubectl 等约 100 个命令，提供 20 种管道动作（按行保留/删除、截断、去 ANSI 等），无匹配时命令原样透传。通过 snip init 为 14 种 AI 工具安装 hook 或提示注入，也可脱离 AI 工具独立使用；另提供 token 节省报告（snip gain）。从源码安装需 Go 1.25+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明式 YAML 过滤器，与二进制引擎独立演进
- 132 个内置过滤器，覆盖 100 个开发命令
- 为 14 种 AI 编码工具一键安装 hook 或提示注入
- 无匹配命令零开销透传，fail-open 设计

## 适用场景

- 让 Claude Code/Cursor 等 agent 会话少消耗上下文 token
- 在多个 AI 编码工具间统一命令输出压缩策略
- 编写自定义 YAML 过滤器处理团队专属命令
- 脱离 AI 工具单独压缩长命令输出

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L8: **CLI proxy that filters shell output before it reaches your AI coding assistant's context window.** Works with Clau
> L12: snip sits between your AI tool and the shell, filtering output through **declarative YAML pipelines**. Write a YAML

## 星数曲线

```mermaid
xychart-beta
    title "edouard-claude/snip 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 486 --> 500
    line [487, 488, 490, 491, 493, 491, 490, 491, 492, 493, 494, 495, 496, 497, 499]
```

2026-12-03 487 → 2027-01-01 499（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `3f5c3908ba71` · [字段定义](../../DATASET.md)*
