# tikoci/quickchr

⭐ 13 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/tikoci/quickchr) · [官网](https://tikoci.github.io/p/quickchr) · 个人维护

**用 QEMU 下载、启动和管理 MikroTik CHR 虚拟机的 CLI/库**

提供 CLI 与库两种形态，通过 QEMU 下载、创建、启动、停止 MikroTik CHR 虚拟机，面向测试与脚本场景。关键机制：交互式 setup 向导与可脚本化 flag 对齐；支持 qcow2/raw 磁盘、多 NIC 网络（user/shared/bridged/socket/tap）、端口块自动分配（每实例 10 端口）、故障注入实验控制（pause/reset/link/fault/capture）。将启动管理与开机后配置分离，后者仅在 RouterOS 7.20.8+ 上验证。依赖 Bun 运行时与 QEMU（含 qemu-img），arm64 需 UEFI 固件。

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

- CLI 与库同构：flag 与 StartOptions/ChrInstance 方法 1:1 对应
- 故障注入实验控制：pause、reset、link、fault、capture
- 每实例自动分配 10 端口块，支持多 NIC 与端口转发
- 区分 boot-only 管理与 post-boot provisioning（后者限 7.20.8+）

## 适用场景

- 在 CI 或本地为网络测试脚本快速拉起一次性 CHR 实例
- 搭建双机故障演练实验（链路中断、重启、抓包）
- 自动化准备带指定用户、许可与包的 RouterOS 测试环境

## 场景标签

 · 领域:网络/基础设施测试工具

## 证据(README 行号)

> L3: CLI and library to download, launch, and manage MikroTik CHR virtual machines via QEMU.
> L9: - Bun runtime, 1.4.3 or newer
> L32: Running in a Claude Code cloud session or another proxied sandbox with no KVM? See

## 星数曲线

```mermaid
xychart-beta
    title "tikoci/quickchr 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-03 10 → 2027-01-01 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `eacb73e3baf2` · [字段定义](../../DATASET.md)*
