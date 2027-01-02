# ChaoyiHuang/sandswap

⭐ 33 · Go · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/ChaoyiHuang/sandswap) · [官网](https://chaoyihuang.github.io/sandswap/) · 个人维护

**为 AI Agent 提供计算-磁盘解耦的 tinyVM 沙箱池**

Sandswap 将硬件隔离的 tinyVM 池化为纯计算资源，Agent 的根文件系统（SandFS）通过 virtio-fs 按需热挂载、空闲后异步换出，无需快照持久化；单 tinyVM 可每秒轮转 50–100 个 Agent。Agent 经 MCP 或 HTTPS 接入，无需 SDK 与代码改动，README 给出 Claude Code 通过 .mcp.json 一键接入的示例。要求 Linux KVM 宿主（内核 ≥5.10），提供预编译发布版与源码构建两条安装路径，支持单节点 systemd 部署与 etcd 分布式模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- compute-disk 解耦架构：SandFS 经 virtio-fs 热挂载/异步换出，免快照恢复
- MCP（12 个工具）与 HTTP 双接口，Agent 无需 SDK 与代码改动
- 自定义硬化 guest kernel + PID 1 warden + sandvmm + 宿主防御的 4 层隔离
- 支持后台任务与同步工具调用并存，架构可延伸至 serverless 场景

## 适用场景

- 为执行工具调用的 AI Agent 提供毫秒级隔离沙箱
- 为 Claude Code 编码循环提供隔离运行环境
- 大规模 Agent 并发场景下降低沙箱资源占用
- 对 egress 流量策略有要求的安全隔离部署

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: - **No SDK, no code changes.** Agents can connect over MCP or HTTPS.
> L65: Agents can use Sandswap sandboxes through the HTTPS and MCP interfaces.
> L84: Linux with KVM (`/dev/kvm`, `/dev/vhost-vsock`); host kernel ≥ 5.10 covers

## 星数曲线

```mermaid
xychart-beta
    title "ChaoyiHuang/sandswap 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 35
    line [8, 12, 13, 17, 19, 20, 21, 23, 24, 26, 27, 29, 31, 32, 33, 33]
```

2026-12-04 8 → 2027-01-02 33（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fa8efa5bd84f` · [字段定义](../../DATASET.md)*
