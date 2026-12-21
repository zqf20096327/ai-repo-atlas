# freesdn/freesdn

⭐ 11 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/freesdn/freesdn) · [官网](https://freesdn.org) · 个人维护

**自托管多厂商网络设备统一管理平台，一个 UI 管所有基础设施**

自托管的厂商中立基础设施控制器：通过归一化各厂商原生控制器的 API，把交换机/AP、防火墙、摄像头、VoIP、虚拟化、存储等纳入统一 Web UI 与 REST API，并提供共享的组织/站点数据模型、RBAC、凭据保险库、审计日志与自动化层。面向拥有多厂商设备的 homelab 用户和小型 MSP。按 10 个可独立加载的模块组织，AI 助手为实验性模块；支持厂商按 Production/Beta/Preview 分级标注成熟度。Linux amd64 自托管运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 10 个可独立启用的模块：网络/防火墙/摄像头/VoIP/虚拟化/备份/可观测性/AI 助手等
- 多厂商适配器矩阵（Omada、OPNsense、MikroTik、Proxmox、Hikvision、UniFi 等）并标注成熟度分级
- 组织→站点→设备层级、RBAC、凭据加密与分阶段 apply 操作
- AI 助手模块：多 provider LLM 聊天，可对实时基础设施数据调用工具

## 适用场景

- 把 Omada、OPNsense、Hikvision 等多个厂商控制台合并成一个 UI 管理
- 给 homelab 或小型 MSP 做统一的网络设备观测与配置备份
- 通过 n8n 工作流桥接和插件钩子对基础设施做自动化

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L42: FreeSDN is a unified management plane for mixed-vendor infrastructure: network switches and APs, firewalls, cameras
> L63: |**AI Assistant**|Multi-provider LLM chat with tool calling against live infrastructure data -- experimental, usefu
> L46: **Who it is for:** Homelabbers and small MSPs with mixed-vendor stacks who want one UI instead of eight. SMBs that 

## 星数曲线

```mermaid
xychart-beta
    title "freesdn/freesdn 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-18 10 → 2026-12-21 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `64bbb711b0bf` · [字段定义](../../DATASET.md)*
