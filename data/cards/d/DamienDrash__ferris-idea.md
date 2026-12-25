# DamienDrash/ferris-idea

⭐ 26 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/DamienDrash/ferris-idea) · [官网](https://damiendrash.github.io/ferris-idea/) · 个人维护

**Rust 原生 IDE：400+ 操作即 MCP 工具，供自带 AI 代理调用**

用 Rust 编写的桌面 IDE，单窗口集成编辑器、语言服务器代码洞察、DAP 调试器、Git、SQL 数据库工具、HTTP 客户端与终端。其定位是「IDE AI harness」：433 个操作以类型化 MCP 工具暴露，用户自带的代理可在 IDE 内改符号、断点、执行 SQL，写操作受按工作区授予的 18 项权限与按连接的数据库权限约束。当前仅 macOS Apple Silicon 有签名构建，Linux 提供未签名包，无 Windows 构建；无账号、无许可检查、未做外部安全审查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 433 个 IDE 操作暴露为类型化 MCP 工具，写操作按 18 项工作区权限检查
- Agents 标签页可在窗口内运行 Claude Code 及 ACP 代理，默认改动前询问
- 内置 SQL 客户端：结果网格、ER 图、schema 对比，13 个连接器实测
- 内联代码补全可接入自定义端点，如本地小模型

## 适用场景

- 让 AI 代理通过调试器、数据库会话与重构操作 IDE 而非 shell
- 在 macOS Apple Silicon 上使用免费开源的 IDE 与 SQL 客户端
- 观察代理在窗口内工作并逐项审批其变更

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L40: Ferris IDEA is a desktop IDE written in Rust: editor, code insight through language servers,
> L42: **IDE AI harness**: more than 400 of its operations are typed MCP tools, so an agent you bring can
> L47: of it. One human project owner decides scope and approvals, and its functional target is the scope of IntelliJ IDEA

## 星数曲线

```mermaid
xychart-beta
    title "DamienDrash/ferris-idea 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1 --> 28
    line [3, 5, 6, 7, 8, 9, 12, 14, 16, 17, 24, 26]
```

2026-12-04 3 → 2026-12-25 26（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `5c324d1a4f7c` · [字段定义](../../DATASET.md)*
