# turin-dev/rish-mcp

⭐ 40 · Go · MIT · 推送 2026-12-07 · [GitHub](https://github.com/turin-dev/rish-mcp) · 个人维护

**让 AI 客户端通过 MCP 远程执行 Android 设备 adb shell 的自托管工具**

由 Go 中继与 Android Kotlin agent 组成：agent 以 uid 2000 权限执行设备 shell，仅发起出站 WebSocket 连接到用户自托管的中继；AI 客户端经 MCP over Streamable HTTP 连接中继，使用 bearer token 鉴权，提供 list_devices 与 run_shell 两个工具。无需 root、Shizuku 或常驻 PC，设备不需接受入站连接，可在 NAT/CGNAT 后使用。定位为单用户自用，非多租户平台；重写版仍处预览阶段，未完成真机稳定发布门禁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无需 root 与 Shizuku，Android 应用直连设备自身 adbd
- 仅出站 WebSocket 连接，手机端无需开放入站端口
- 自托管 Go 中继，凭据与命令流量留在自控基础设施
- 提供 Docker 安装脚本与 npx 配置工具，可自动配置 MCP 客户端

## 适用场景

- 让 Claude 等 MCP 客户端远程在 Android 设备上执行 shell 命令
- 设备处于 NAT/CGNAT 后无法接受入站连接时远程管理手机
- 自托管环境中集中管理多台 Android 测试设备

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: rish-mcp exposes an Android device's own shell (`uid 2000`, equivalent to `adb shell`) as MCP tools for AI clients.
> L22: The Android agent opens an **outbound-only WebSocket** to a relay you control. AI clients connect to that relay thr
> L36: - **MCP-native** — exposes `list_devices` and `run_shell` through a remote Streamable HTTP MCP endpoint.

## 星数曲线

```mermaid
xychart-beta
    title "turin-dev/rish-mcp 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 31 --> 41
    line [32, 33, 34, 35, 36, 38, 39, 40, 40]
```

2026-11-27 32 → 2026-12-26 40（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ce8c3ed9868f` · [字段定义](../../DATASET.md)*
