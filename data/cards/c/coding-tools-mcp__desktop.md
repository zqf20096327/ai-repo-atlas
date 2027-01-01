# coding-tools-mcp/desktop

⭐ 45 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/coding-tools-mcp/desktop) · 组织维护

**给开发者管理 Coding Tools MCP 服务的桌面端**

基于 Rust + Tauri 2、React/TypeScript/Mantine 界面的本地优先桌面应用，用于启动和管理外部 Coding Tools MCP Python 进程。提供工作区创建、Safe/Trusted 权限模式、工具调用历史展示（依赖具备事件日志的 Core 版本）、Cloudflare Tunnel/FRP 远程访问、Bearer/URL token/Basic/OAuth 四种认证、进程生命周期与日志轮转管理。提供 macOS/Windows/Linux x64 原生安装包，pip 包仅作启动器，不安装 GUI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 管理外部 Coding Tools MCP Python 进程的工作区与生命周期
- Safe/Trusted 权限模式与 Core 权限检查并行
- 支持 Cloudflare Quick/Named Tunnel 与 FRP 远程访问及四种认证方式
- 工具调用历史展示真实结构化事件，不采集参数与结果

## 适用场景

- 在桌面端启动、配置和监控 Coding Tools MCP 服务
- 通过 Cloudflare Tunnel 或 FRP 从外部客户端访问本地 MCP
- 为不同项目工作区设置不同的权限模式

## 场景标签

 · 领域:开发者工具/AI 生态

## 证据(README 行号)

> L3: A local-first **Rust + Tauri 2** application with a **React, TypeScript and Mantine** interface. It manages an exter
> L103: - `crates/desktop-manager`: Rust configuration, core adapter, process lifecycle, structured history, bounded logs,

## 星数曲线

```mermaid
xychart-beta
    title "coding-tools-mcp/desktop 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 48
    line [12, 13, 21, 23, 30, 33, 36, 37, 38, 39, 41, 43, 44, 43, 44, 45, 45]
```

2026-12-03 12 → 2027-01-01 45（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `fff20730ca02` · [字段定义](../../DATASET.md)*
