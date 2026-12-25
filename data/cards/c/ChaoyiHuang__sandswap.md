# ChaoyiHuang/sandswap

⭐ 27 · Go · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/ChaoyiHuang/sandswap) · [官网](https://chaoyihuang.github.io/sandswap/) · 个人维护

**为 AI agent 提供毫秒级复用的 microVM 沙箱基础设施**

以计算与磁盘解耦的 tinyVM 架构构建的 agent 沙箱运行时：定制精简 guest kernel 无内置 rootfs，通过 virtio-fs 按需挂载 SandFS 根目录，pip/apt 安装可跨轮次保留；空闲后异步换出并清除状态。Agent 经 MCP 或 HTTP 接口使用沙箱，无需 SDK 与代码改动，支持多网关部署（etcd+DNS 路由）、Prometheus 监控与 Kubernetes 部署。要求 Linux 宿主机提供 KVM 与 vhost-vsock。采用 BSL 1.1 许可，2028-11-30 起转为 Apache-2.0，年营收超 10 亿美元的实体生产使用需授权。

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

- tinyVM 复用基准：单实例每秒复用至多 183 次，冷启动约 2.3 ms、温启动约 0.96 ms
- SandFS 动态换入换出，文件与 pip/apt 安装跨轮次持久
- 提供 MCP（12 个工具）与 HTTP 两类接口，agent 无需 SDK
- 4 层隔离：定制 guest kernel、PID 1 warden、sandvmm 与宿主防御

## 适用场景

- 为 AI agent 的工具调用提供低延迟隔离执行沙箱
- 降低按 agent 分配 microVM 的沙箱运行成本
- serverless 场景下的毫秒级沙箱复用
- 需要 egress 凭证与网络策略管控的 agent 环境

## 场景标签

 · 领域:AI 基础设施/agent 沙箱

## 证据(README 行号)

> L44: Agents can use Sandswap sandboxes through the HTTPS and MCP interfaces.
> L80: MCP (`POST /mcp`, 12 tools) ·

## 星数曲线

```mermaid
xychart-beta
    title "ChaoyiHuang/sandswap 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 7 --> 28
    line [8, 12, 13, 17, 19, 20, 21, 23, 24, 26, 27]
```

2026-11-26 8 → 2026-12-25 27（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b44f8c6abf50` · [字段定义](../../DATASET.md)*
