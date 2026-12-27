# ChaoyiHuang/sandswap

⭐ 31 · Go · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/ChaoyiHuang/sandswap) · [官网](https://chaoyihuang.github.io/sandswap/) · 个人维护

**为 AI agent 提供毫秒级复用 microVM 沙箱的基础设施**

以计算与磁盘解耦的 tinyVM 架构提供 AI agent 沙箱：纯计算 VM 无内置 rootfs，agent 的 SandFS 根目录按需经 virtio-fs 挂载（冷约 2.3ms、热约 0.96ms），闲置后异步换出并清理状态，单个 tinyVM 每秒可复用至 183 次。Agent 通过 HTTPS 与 MCP 接口访问沙箱（12 个 MCP 工具），自带 4 层隔离、不可伪造的流量标识与第三方 egress 策略执行。宿主需 Linux KVM（内核 ≥5.10），提供预编译 release 与源码构建两条路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 计算-磁盘解耦 tinyVM：无 boot、无镜像拉取，冷启动约 2.3ms
- SandFS 异步换出实现毫秒级 VM 复用与状态清理
- 提供 MCP（POST /mcp，12 工具）与 HTTPS 两种接入接口
- 自研加固 guest kernel、PID 1 warden、sandvmm 等 4 层隔离

## 适用场景

- 为 AI agent 的工具调用提供低延迟隔离执行沙箱
- 用 Claude Code 等工具型 agent 接入命令执行与文件操作
- 以 Kubernetes 或单机 systemd 方式部署沙箱服务
- 需要持久化 pip/apt 安装结果的 agent 运行环境

## 场景标签

 · 领域:AI 基础设施/agent 运行环境

## 证据(README 行号)

> L46: Agents can use Sandswap sandboxes through the HTTPS and MCP interfaces.
> L82: Agents themselves need no SDK and no code changes — point the tool backend

## 星数曲线

```mermaid
xychart-beta
    title "ChaoyiHuang/sandswap 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 6 --> 33
    line [8, 12, 13, 17, 19, 20, 21, 23, 24, 26, 27, 29, 31]
```

2026-11-28 8 → 2026-12-27 31（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `251c8ab79532` · [字段定义](../../DATASET.md)*
