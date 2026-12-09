# ramnezer/herodium

⭐ 36 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/ramnezer/herodium) · 个人维护

**给开发者的一体化 Linux 安全防护框架，整合多引擎防御**

Herodium 以特权后台服务形式运行，将实时文件监控、USB 外接介质扫描、基于 ClamAV 的进程与文件检测（支持隔离/删除/告警动作）、可选 Falco（eBPF 驱动、alert-only）运行时行为监控、基于 Maltrail 日志的网络阻断（iptables/ipset）、AppArmor/sysctl/ZRAM/Fail2Ban 加固与 systemd 定时扫描整合为模块化系统。安装器提供 Timeshift 快照、供应链锁定（SHA-256 哈希、stage 部署与自动回滚）。定位为种子框架而非企业套件，建议先在 VM/沙箱测试；仅支持 apt/systemd 的 Debian 系发行版，需 root 权限。主题含 ai 标签，但 README 未描述 AI 机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整合 ClamAV、Falco、Maltrail、AppArmor、Fail2Ban 等系统级组件的多层防御
- Falco 集成为单向 alert-only 事件流，不做自动处置，仅加载 ERROR+ 高信号规则
- 安装器提供 staged 部署、SHA-256 哈希锁定与失败自动回滚
- 威胁处置绑定 (device, inode) 校验，拒绝作用于被替换路径

## 适用场景

- 在 Debian/Ubuntu 机器上搭建可定制的实时主机防护
- 测试与研究 Linux 防御工具的整合方案
- 对 USB 外接介质与运行中进程做自动查杀

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L4: > Herodium is a developer-oriented Linux security framework for testing, research, and controlled deployments.
> L13: **Herodium** is a developer-oriented Linux security project designed as a **seed framework** for building and testi
> L15: It runs as a privileged background engine and combines multiple defensive layers into one modular system: real-time

## 星数曲线

```mermaid
xychart-beta
    title "ramnezer/herodium 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-20", "2026-12-09"]
    y-axis "stars" 35 --> 38
    line [36, 37, 36, 36]
```

2026-11-10 36 → 2026-12-09 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 low · 依据 README sha `5f57ae6f9d53` · [字段定义](../../DATASET.md)*
