# AnasProgrammer2/netcopilot

⭐ 15 · TypeScript · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/AnasProgrammer2/netcopilot) · [官网](https://netcopilot.app) · 个人维护

**面向网络工程师的 SSH 客户端，内置 ARIA 诊断助手**

基于 Electron 的跨平台 SSH/Telnet/Serial 客户端，覆盖会话管理、SFTP、端口转发、跳板机、串口控制台与加密凭据库。AI 部分 ARIA 读取会话输出做只读诊断（show/ping/traceroute），给出根因与变更计划，变更需人工批准并借助设备自身回滚机制（Junos commit confirmed 等）保障安全。支持多平台设备 playbook、三种 ARIA 权限模式与生产/测试/实验环境标记。AI 为可选功能，可自带 API key 或本地模型运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ARIA 三种权限模式：Investigate（只读）/Change（批准后执行）/Autopilot（仅实验环境）
- 变更流程含配置快照、预检查、设备侧回滚定时器与一键保留/回滚
- 支持按厂商 playbook 诊断：Cisco ASA packet-tracer、FortiGate diagnose debug flow、Palo Alto test security-policy-match
- Auto Watch 侧栏随命令输出提示异常

## 适用场景

- 日常管理 Cisco/Juniper/Arista 等多厂商网络设备的 SSH 会话
- BGP/OSPF 等故障时让 ARIA 做只读根因诊断
- 需要审批流程与回滚保障的网络变更操作
- NOC 团队做一致性的一线诊断

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  The SSH client for network engineers — with an AI copilot that asks first.
> L28: - **A complete, free SSH client.** Sessions, SFTP, port forwarding, jump hosts, serial consoles, snippets and an en

## 星数曲线

```mermaid
xychart-beta
    title "AnasProgrammer2/netcopilot 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-22", "2027-01-01"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-03 14 → 2027-01-01 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ed672e833358` · [字段定义](../../DATASET.md)*
