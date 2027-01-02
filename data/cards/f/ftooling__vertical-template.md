# ftooling/vertical-template

⭐ 11 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/ftooling/vertical-template) · [官网](https://ftooling.dev/vertical-template/) · 组织维护

**为 fcode 生成声明式 v2 vertical pack 与 MCP 服务的模板**

面向 fcode 生态开发者的脚手架模板：Cargo workspace 内含 core 契约 crate、基于 rmcp 的 stdio MCP 服务器、SHA-256 schema 锁、v2 Vertical Pack 清单、声明式 UI 面板快照、CI 与卫生检查。核心机制是 hydration 脚本：复制目录树、按 slug 重命名标识符、改写插件清单、从 accent 色派生文字色、可自动执行 cargo fmt，并从生成的仓库中移除脚本自身。许可证为 AGPL-3.0-or-later。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- python3 hydration 脚本按 slug 一键生成新 vertical 仓库
- 内置 rmcp stdio MCP 服务器，提供 panel_snapshot 与 vertical_info 两个工具
- SHA-256 schema 锁：工具 schema 不匹配时服务器拒绝启动
- 内置 cargo fmt/clippy 测试、actionlint、cargo deny 等检查流程

## 适用场景

- 为 fcode 快速创建新的 vertical pack 项目
- 搭建与 fcode 插件清单配套的 MCP 服务器
- 复用带 schema 锁与 CI 检查的项目模板结构

## 场景标签

 · 领域:开发者工具/插件模板

## 证据(README 行号)

> L4: core contract crate, a working stdio MCP server built on `rmcp`, a SHA-256
> L17: The hydrator copies this tree, renames `vertical-core` / `vertical-mcp` and

## 星数曲线

```mermaid
xychart-beta
    title "ftooling/vertical-template 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-02"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-26 11 → 2027-01-02 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f22fed7d68a8` · [字段定义](../../DATASET.md)*
