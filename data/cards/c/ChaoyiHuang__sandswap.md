# ChaoyiHuang/sandswap

⭐ 33 · Go · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/ChaoyiHuang/sandswap) · [官网](https://chaoyihuang.github.io/sandswap/) · 个人维护

**为 AI Agent 提供计算与磁盘解耦的 tinyVM 沙箱池**

以池化 tinyVM 作为纯计算资源，Agent 的根文件系统（SandFS）通过 virtio-fs 按需热挂载、空闲后异步换出，从而在多个 Agent 间轮转复用同一 tinyVM，无需逐 Agent 写快照。对外提供 MCP（12 个工具）与 HTTPS 两类接口，Agent 无需 SDK 或改代码即可接入；自带 4 层隔离（定制内核、PID 1 warden、sandvmm、宿主防御）。要求 Linux + KVM 主机；预编译发布包可直接部署，也可从源码构建。许可为 BSL 1.1，年收入低于 10 亿美元者免费使用，2028-11-30 起转 Apache-2.0。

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

- 计算与磁盘解耦：SandFS 经 virtio-fs 热挂载/异步换出，单 tinyVM 每秒最多轮转 183 次
- MCP（POST /mcp，12 工具）与 HTTPS 双接口，Agent 无 SDK、无代码改动接入
- 4 层隔离：定制加固 guest 内核、PID 1 warden、sandvmm、宿主防御
- 支持单节点 systemd 部署与 etcd+DNS+TLS 分布式模式，提供 sandctl CLI

## 适用场景

- 为执行工具调用的 AI Agent 提供硬件隔离沙箱
- Claude Code 等编码 Agent 的整套循环在 tinyVM 内运行
- 以毫秒级轮转复用降低大规模 Agent 沙箱的资源占用
- 扩展到 serverless 场景的短时任务执行

## 场景标签

 · 领域:AI 基础设施/Agent 沙箱

## 证据(README 行号)

> L14: - **No SDK, no code changes.** Agents can connect over MCP or HTTPS.
> L65: Agents can use Sandswap sandboxes through the HTTPS and MCP interfaces.
> L84: Linux with KVM (`/dev/kvm`, `/dev/vhost-vsock`); host kernel ≥ 5.10 covers

## 星数曲线

```mermaid
xychart-beta
    title "ChaoyiHuang/sandswap 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6 --> 35
    line [8, 12, 13, 17, 19, 20, 21, 23, 24, 26, 27, 29, 31, 32, 33]
```

2026-12-03 8 → 2027-01-01 33（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `107b568ca26b` · [字段定义](../../DATASET.md)*
