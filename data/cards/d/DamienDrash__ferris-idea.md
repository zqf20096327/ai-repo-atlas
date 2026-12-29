# DamienDrash/ferris-idea

⭐ 118 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/DamienDrash/ferris-idea) · [官网](https://damiendrash.github.io/ferris-idea/) · 个人维护

**Rust 编写的开源 IDE，内置 SQL 客户端与供 AI 代理调用的 MCP 服务器**

桌面 IDE：编辑器、代码洞察、重构、调试器、Git、数据库工具、HTTP 客户端与终端集成在单一原生窗口，定位对齐 IntelliJ IDEA Ultimate 的功能范围（53/57 个功能区域已并排核对）。同一批操作以 507 个 MCP 工具暴露，代理（如 Claude Code）可在用户授权的权限体系（项目 21 项、数据库 4 项权限，本地留日志）下重命名符号、断点或执行 SQL。语言服务器与调试适配器需另行安装；窗口仅在 macOS Apple Silicon 上验证；无外部安全审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 507 个 MCP 工具，代理在授权体系内操作调试器、数据库与重构
- 内置 SQL 客户端：SQL 控制台、结果网格编辑、ER 图、查询计划、schema 比对生成迁移脚本
- 支持 Python/Java/Go/Rust 等 15 种语言的补全、检查与跨文件重构
- 按 hunk 审阅代理改动、识别每行由哪个代理写入

## 适用场景

- 在一个原生窗口里同时写代码和查数据库
- 让 AI 代理通过 MCP 使用调试器与数据库会话而非 shell
- 审阅代理写入的代码并追踪每一行的来源
- 需要开源免费、无账号无许可校验的 IDE

## 场景标签

 · 领域:开发者工具/IDE

## 证据(README 行号)

> L5:  An open-source IDE written in Rust, with a built-in SQL client.
> L48: The same operations are MCP tools. An agent such as Claude Code can
> L135: **Work with agents.** On macOS, run Claude Code and other agents in the window and review what they wrote by

## 星数曲线

```mermaid
xychart-beta
    title "DamienDrash/ferris-idea 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 129
    line [3, 5, 6, 7, 8, 9, 12, 14, 16, 17, 24, 26, 43, 95, 118, 118]
```

2026-12-04 3 → 2026-12-29 118（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8670dcd8227f` · [字段定义](../../DATASET.md)*
