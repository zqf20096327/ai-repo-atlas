# openai/tart-guest-agent

⭐ 45 · Go · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/openai/tart-guest-agent) · 组织维护

**Tart 虚拟机内运行的 guest agent 守护服务**

运行在 Tart VM 内部的轻量后台服务，提供主机与客户机之间的增强通信：自动磁盘扩容（以 launchd daemon 方式调用）、基于 SPICE vdagent 的 macOS 剪贴板共享（launchd agent 方式）、tart exec 命令执行 RPC 支持，以及不依赖 DHCP/ARP 表解析 VM IP 地址。Linux 提供 .deb/.rpm/.apk 预编译包，macOS 支持 Homebrew 与手动安装。支持 --exec-wrapper 为托管镜像配置固定的命令前缀。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动磁盘扩容、剪贴板共享、tart exec、IP 解析四类功能
- 按 --run-daemon/--run-agent 组件组启动适配上下文的特性
- Linux 提供 .deb/.rpm/.apk 预编译包，macOS 支持 Homebrew
- --exec-wrapper 支持托管镜像配置固定命令前缀，客户端不可禁用

## 适用场景

- 在 macOS 虚拟机内启用主机与客户机间剪贴板共享
- 虚拟机磁盘空间不足时自动扩容
- 无需依赖 DHCP 租约即可解析 VM 的 IP 地址
- 为托管镜像统一注入环境变量或命令包装

## 场景标签

 · 领域:虚拟化/系统工具

## 证据(README 行号)

> L3: A guest agent for Tart VMS is a lightweight background service that runs inside the virtual machine and enables enha
> L7: * Automatic disk resizing for macOS VMs with recovery partition removed (`--resize-disk`)
> L56: brew install openai/tools/tart-guest-agent

## 星数曲线

```mermaid
xychart-beta
    title "openai/tart-guest-agent 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 40 --> 46
    line [41, 42, 43, 44, 45, 45]
```

2026-11-07 41 → 2026-12-07 45（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `eeb4c443b121` · [字段定义](../../DATASET.md)*
