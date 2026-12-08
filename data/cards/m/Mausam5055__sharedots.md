# Mausam5055/sharedots

⭐ 9 · Rust · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/Mausam5055/sharedots) · [官网](sharedots.vercel.app) · 组织维护

**跨设备闲散算力组网的分布式执行网格，附 P2P 远控与 AI 控制**

将多台笔记本/工作站/云节点的空闲 CPU、RAM 与 GPU 汇聚为一个容错执行集群：Rust + Wasmtime worker 运行时、HMAC-SHA256 签名任务清单、WASI 沙箱与 OCI 网络隔离、work-stealing 分片调度；配套 60fps P2P 桌面串流（Remote-Dots）与自主 AI 控制（RemoteDots AI，33 个 agent 工具、移动端虚拟摇杆）。提供 Windows .exe 与 Android .apk 预编译包、CLI/TUI、Python @remote SDK，控制面可本地或 Render/Vercel 自托管，经 Tailscale 组网免端口转发。README 说明百毫秒以下小任务分布式传输存在延迟开销。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 闲置 CPU/RAM/GPU 池化为容错执行集群，work-stealing 微分片与租约防囤积
- HMAC 签名清单 + Wasmtime WASI fuel/内存上限 + OCI --network=none 沙箱隔离
- 统一编排与 60fps P2P 桌面串流、AI 移动端控制（33 个工具、视觉/STT 后端）
- 分布式 ML：数据/模型/流水线并行、.npy 聚合、8 个可运行示例

## 适用场景

- 把实验室与个人电脑的闲置硬件拼成跑 ML 训练与矩阵扫描的集群
- 替代 SSH 隧道与独立远控工具，在集群节点上直接操作远程桌面
- 在朋友或组员机器上运行不受信任代码时做沙箱隔离
- 通过 Tailscale 免端口转发组多机网格

## 场景标签

 · 领域:分布式计算/远程桌面基础设施

## 证据(README 行号)

> L126: |**Complex Setup (Kubernetes / Ray / Slurm)**|Requires homogeneous Linux VMs, root privileges, YAML manifests, and
> L5: ### *Unified Distributed Compute Fabric, Distributed ML Execution Mesh & 60fps P2P Remote Control Plane*

## 星数曲线

```mermaid
xychart-beta
    title "Mausam5055/sharedots 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 5 --> 10
    line [6, 7, 8, 9, 9]
```

2026-12-03 6 → 2026-12-08 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 low · 依据 README sha `7edc83e7539f` · [字段定义](../../DATASET.md)*
