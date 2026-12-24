# BrokkAi/bifrost

⭐ 25 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/BrokkAi/bifrost) · [官网](http://bifrost.slopcop.com/) · 组织维护

**为 AI 编码代理与编辑器提供多语言静态代码分析的工具箱**

Brokk 用 Rust 编写的静态分析工具箱，为 13 种语言（C/C++/C#/Go/Java/JS/Kotlin/PHP/Python/Ruby/Rust/Scala/TypeScript）提供统一中间表示，支持解析未构建或部分损坏的工作区并提供跨语言结构化查询（JSON CodeQuery 与 RQL）。同一分析器通过 MCP 工具暴露给编码代理、以 LSP 服务编辑器，并提供 CLI、Python 与 Rust 接口。具备快照隔离、增量更新、内容缓存与 git/worktree 感知，面向活跃的大型仓库；核心以 Apache-2.0 开源并存在商业使用条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 种语言的统一中间表示与跨语言结构查询（RQL/JSON CodeQuery）
- 同一分析器通过 MCP、LSP、CLI、Python、Rust 多接口暴露
- 快照隔离、增量更新与内容缓存支持活跃仓库
- 提供 checksum 校验的预编译二进制，覆盖 macOS/Linux/WSL/Termux

## 适用场景

- 给 MCP 编码代理接入仓库级代码检索与调用关系查询
- 在编辑器中通过 LSP 获得多语言代码导航
- 对混合语言大型仓库做跨语言引用与调用分析
- 用保存的 RQL 查询做可复现的脚本化代码审计

## 场景标签

 · 领域:开发工具/代码智能

## 证据(README 行号)

> L20: `bifrost` is Brokk's Rust-based static analysis toolbox for AI coding harnesses,
> L32: - **Built for agents and editors.** Expose structured MCP tools to coding
> L33:  agents, LSP features to editors, and the same analyzer through the CLI,

## 星数曲线

```mermaid
xychart-beta
    title "BrokkAi/bifrost 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-14", "2026-12-18", "2026-12-24"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-11-25 23 → 2026-12-24 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8dd8fa88808d` · [字段定义](../../DATASET.md)*
