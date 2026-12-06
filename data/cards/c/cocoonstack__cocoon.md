# cocoonstack/cocoon

⭐ 274 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/cocoonstack/cocoon) · [官网](https://cocoonstack.github.io/cocoon/) · 组织维护

**基于 Cloud Hypervisor 的轻量级 MicroVM 引擎，面向 AI 沙箱等场景**

以 Go 编写的轻量 MicroVM 引擎，默认使用 Cloud Hypervisor 后端，另支持 Firecracker。核心机制包括：支持从容器镜像仓库拉取 OCI 镜像（含 kernel+rootfs 分层与 EROFS blob 缓存）及 HTTP(S) 云镜像自动 qcow2 转换；通过 reflink 实现运行中 VM 的快照与克隆（写时复制恢复内存）；提供 Docker 风格 CLI（create/run/clone/exec 等）、CNI 网络（TC redirect）、内存 balloon、hugepages、热迁移与 Windows 11 客户机支持。仓库描述中列出的适用场景包括 AI 沙箱、云桌面与临时环境。安装方式为下载 release 二进制或 make 源码构建，仅限 Linux。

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

- 双 hypervisor 后端：Cloud Hypervisor（默认）与 Firecracker（--fc）
- 运行中 VM 的快照与克隆，克隆以写时复制恢复内存
- Docker 风格 CLI 与 OCI/云镜像支持
- CNI 网络（TC redirect）、热迁移、Windows 客户机支持

## 适用场景

- 为 AI agent 提供隔离的沙箱运行环境
- 快速克隆开发环境并赋予新网络身份
- 在 Linux 主机上运行 Windows 11 虚拟机
- 跨节点迁移运行中的 VM

## 场景标签

 · 领域:虚拟化/基础设施

## 证据(README 行号)

> L3: Lightweight MicroVM engine with dual hypervisor backends: Cloud Hypervisor (default) and Firecracker.
> L10: - **Docker-like CLI** — `create`, `run`, `start`, `stop`, `list`, `inspect`, `console`, `exec`, `rm`, `clone`, `sta

## 星数曲线

```mermaid
xychart-beta
    title "cocoonstack/cocoon 星数(近 12 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-06"]
    y-axis "stars" 254 --> 275
    line [255, 260, 263, 264, 266, 268, 269, 271, 272, 273, 274, 274]
```

2026-11-06 255 → 2026-12-06 274（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `d6dd67b1b05a` · [字段定义](../../DATASET.md)*
