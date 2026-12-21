# wauputr4/agent-proxmox

⭐ 10 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/wauputr4/agent-proxmox) · [官网](https://skills.sh/wauputr4/agent-proxmox/proxmox-host-operator) · 个人维护

**面向 AI agent 的 Proxmox VE 运维技能：巡检、备份与事故处理**

一个供 AI agent 加载的技能包，用于在单机或集群上操作 Proxmox VE，覆盖 QEMU 虚拟机、LXC 容器、存储压力、备份与恢复演练、迁移与虚拟机服务恢复。入口为 SKILL.md，路由到节点/虚拟机排查、升级备份、网络变更与事故记录等 runbook。附带只读收集脚本，在持有虚拟机的节点上运行，可按 LXC/VM ID 限定报告范围；报告含容量与状态检查，每条命令有超时限制，并提示报告可能含基础设施名称、分享前需人工审查。MIT 许可。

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

- SKILL.md 路由到节点/虚拟机排查、升级备份、网络变更与事故记录 runbook
- 只读巡检脚本 collect-proxmox-triage.sh，可按 --lxc/--vm ID 限定范围
- 每条命令带时间限制的容量与状态检查报告

## 适用场景

- 让 agent 辅助排查 Proxmox 节点与虚拟机故障
- 执行备份与恢复演练以及虚拟机迁移流程
- 生成宿主机容量与状态巡检报告供人工审查

## 场景标签

 · 领域:基础设施运维

## 证据(README 行号)

> L6: An agent skill for operating Proxmox VE on a single host or a cluster. It covers QEMU VMs, LXC containers, storage p
> L12: Start with SKILL.md. It routes to the runbooks for node and guest triage, upgrades and backups, network changes, an

## 星数曲线

```mermaid
xychart-beta
    title "wauputr4/agent-proxmox 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-21"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-19 10 → 2026-12-21 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `7db81396cb33` · [字段定义](../../DATASET.md)*
