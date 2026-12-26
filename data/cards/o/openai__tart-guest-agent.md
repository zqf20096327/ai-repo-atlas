# openai/tart-guest-agent

⭐ 48 · Go · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/openai/tart-guest-agent) · 组织维护

**Tart 虚拟机的客户机代理：宿主与虚拟机通信及磁盘自动扩容**

运行在 Tart 虚拟机内部的轻量后台服务，提供四项功能：移除恢复分区的 macOS 虚拟机自动磁盘扩容、基于自研 SPICE vdagent 的剪贴板共享、`tart exec` 命令执行支持、以及不依赖 DHCP/ARP 表的 VM IP 地址解析。RPC 服务仅接受来自宿主的连接。Linux 提供 .deb/.rpm/.apk 预编译包，macOS 提供 Homebrew 与手动安装方式，通过 launchd 以 daemon/agent 形式加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- macOS 虚拟机自动磁盘扩容（launchd daemon 方式运行）
- 基于自研 SPICE vdagent 的剪贴板共享
- 支持 tart exec 与 tart ip --resolver=agent，IP 解析不依赖 DHCP/ARP
- RPC 仅接受宿主连接，处理前关闭客户机本地连接

## 适用场景

- 为 Tart 虚拟机启用宿主与客户机间的剪贴板共享
- 在无恢复分区的 macOS 虚拟机中自动扩展磁盘
- 通过 tart exec 从宿主向虚拟机执行命令

## 场景标签

 · 领域:虚拟化/系统工具

## 证据(README 行号)

> L1: # Guest agent for Tart VMs
> L3: A guest agent for Tart VMS is a lightweight background service that runs inside the virtual machine and enables enha

## 星数曲线

```mermaid
xychart-beta
    title "openai/tart-guest-agent 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-06", "2026-12-10", "2026-12-17", "2026-12-25", "2026-12-26"]
    y-axis "stars" 42 --> 49
    line [43, 44, 45, 46, 47, 48, 48]
```

2026-11-27 43 → 2026-12-26 48（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `907fe4be5798` · [字段定义](../../DATASET.md)*
