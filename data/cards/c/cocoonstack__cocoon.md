# cocoonstack/cocoon

⭐ 274 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/cocoonstack/cocoon) · [官网](https://cocoonstack.github.io/cocoon/) · 组织维护

**面向 AI 沙箱等场景的轻量 MicroVM 引擎**

基于 Cloud Hypervisor（默认）与 Firecracker 双后端的 MicroVM 引擎，以 Linux 二进制发布。提供 Docker 风格 CLI 管理 VM 生命周期，支持 OCI 镜像与云镜像导入、运行中 VM 快照与 reflink 克隆、跨节点热迁移、CNI 网络（TC redirect）、内存气球、大页与 Windows 11 客户机。元数据引擎默认 sqlite，可切换回 json；守护进程可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OCI 镜像与云镜像（自动 qcow2 转换）两种导入方式
- 运行中 VM 快照/克隆，克隆默认内存写时复制
- Firecracker 后端支持约 125ms 启动、每 VM 开销小于 5 MiB
- CNI 网络 + TC redirect 数据路径，支持多 NIC 与 NIC 热调整

## 适用场景

- 为 AI 工作负载提供隔离沙箱环境
- 云桌面场景运行轻量 VM
- 开发环境的快速创建、克隆与迁移

## 场景标签

 · 领域:基础设施/虚拟化

## 证据(README 行号)

> L3: Lightweight MicroVM engine with dual hypervisor backends: Cloud Hypervisor (default) and Firecracker.
> L9: - **OCI VM images** — pull container-registry images with kernel + rootfs layers, content-addressed EROFS blob cache

## 星数曲线

```mermaid
xychart-beta
    title "cocoonstack/cocoon 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-07"]
    y-axis "stars" 254 --> 275
    line [255, 260, 263, 264, 266, 268, 269, 271, 272, 273, 274, 274]
```

2026-11-07 255 → 2026-12-07 274（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `0b8689773613` · [字段定义](../../DATASET.md)*
