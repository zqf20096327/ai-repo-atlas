# kgpp34/KumaBox

⭐ 66 · Go · MIT · 推送 2026-12-01 · [GitHub](https://github.com/kgpp34/KumaBox) · 个人维护 · 中文 README

**面向 AI agent 与不可信负载的 microVM 沙箱运行时**

在 Linux KVM 隔离的 microVM 中运行 agent 负载，底层使用 Cloud Hypervisor。通过 CLI 与带认证的 HTTP API 管理镜像（支持 OCI/Docker 归档导入）、沙箱生命周期、guest 命令执行、文件传输、TAP/eBPF 网络、快照克隆与恢复。架构上由常驻守护进程管理 SQLite 元数据与 VMM 进程，每个沙箱有独立内核与 vsock 通信的 guest agent。要求 Linux、/dev/kvm 与 root 权限；README 提供 CLI 与 API 层面的延迟基准数据，注明测试环境与配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- microVM 级隔离运行 agent/不可信负载，基于 KVM 与 Cloud Hypervisor
- CLI + 认证 HTTP API，提供 Python/TypeScript SDK 及实验性 E2B 适配器
- 快照保存/恢复/克隆与 golden 模板热池（KumaBoxd）
- 镜像支持 OCI 布局与 Docker 归档导入，eBPF/CNI/网桥多种网络后端

## 适用场景

- 为 AI agent 提供隔离执行环境
- 安全地运行不可信代码或自动化任务
- 通过快照克隆快速批量创建同构沙箱实例

## 场景标签

 · 领域:基础设施/沙箱运行时

## 证据(README 行号)

> L3:  A Linux microVM runtime for AI agents.
> L9: KumaBox runs agent workloads in KVM-isolated microVMs backed by Cloud Hypervisor.
> L129: The Python and TypeScript SDKs use the versioned HTTP API.

## 星数曲线

```mermaid
xychart-beta
    title "kgpp34/KumaBox 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-25", "2026-12-03", "2026-12-05"]
    y-axis "stars" 58 --> 67
    line [62, 59, 64, 65, 66, 65, 64, 65, 66, 66]
```

2026-11-02 62 → 2026-12-05 66（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `eb2349812331` · [字段定义](../../DATASET.md)*
