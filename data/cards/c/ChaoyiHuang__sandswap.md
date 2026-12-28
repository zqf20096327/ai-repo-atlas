# ChaoyiHuang/sandswap

⭐ 31 · Go · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/ChaoyiHuang/sandswap) · [官网](https://chaoyihuang.github.io/sandswap/) · 个人维护

**为 AI agent 提供计算-磁盘解耦 tinyVM 沙箱池化运行环境**

Sandswap 池化无状态 tinyVM，通过 SandFS 在执行窗口内热挂载/卸载各 agent 的文件系统，实现单 tinyVM 每秒跨多个 agent 轮换，免去每 agent 的 RAM 快照；提供 MCP（12 个工具）与 HTTPS 两种接入接口，agent 无需 SDK 即可使用。要求 Linux KVM 主机，支持单节点 systemd 部署与 etcd+DNS+TLS 分布式模式；含 egress 策略、Prometheus 集成与 Kubernetes 部署文档。许可采用 BSL 1.1，年收入≥10 亿美元实体生产使用需授权，2028-11-30 起转为 Apache-2.0。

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

- 单 tinyVM 裸金属 KVM 基准下每秒可复用 183 次，冷挂载约 2.3ms、暖挂载约 0.96ms
- MCP 与 HTTPS 双接口，agent 无需 SDK 与代码改动
- 四层隔离：定制加固 guest 内核、PID 1 warden、sandvmm 与宿主防御
- 支持后台长任务、Kubernetes 部署、Prometheus 与 OCI registry 集成

## 适用场景

- 为 AI agent 的代码执行提供毫秒级沙箱轮换
- 在 Kubernetes 或裸金属上部署 agent 沙箱基础设施
- 通过 MCP 将 Claude Code 等编码 agent 的工具执行放入隔离环境

## 场景标签

 · 领域:AI 基础设施/沙箱运行时

## 证据(README 行号)

> L12: - **No SDK, no code changes.** Agents can connect over MCP or HTTPS.
> L60: Agents can use Sandswap sandboxes through the HTTPS and MCP interfaces.
> L79: Linux with KVM (`/dev/kvm`, `/dev/vhost-vsock`); host kernel ≥ 5.10 covers

## 星数曲线

```mermaid
xychart-beta
    title "ChaoyiHuang/sandswap 星数(近 14 点)"
    x-axis ["2026-11-29", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 6 --> 33
    line [8, 12, 13, 17, 19, 20, 21, 23, 24, 26, 27, 29, 31, 31]
```

2026-11-29 8 → 2026-12-28 31（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `56a0d4b60360` · [字段定义](../../DATASET.md)*
