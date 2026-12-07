# KyoMio/dsh-zen-remote

⭐ 40 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/KyoMio/dsh-zen-remote) · [官网](https://zen-remote.com) · 个人维护 · 中文 README

**让多台 DSH 电脑零公网 IP 加密组网共享会话的插件**

DeepSeek Harness 的插件，提供三种角色：peer 节点将多台电脑组成端到端加密的 P2P 虚拟网络（UDP 打洞 + E2EE 中继，无需公网 IP）；host 模式向手机 PWA 和配对桌面端共享会话并支持锁屏 Web Push；client 模式挂载最多 8 个主机的会话。传输按 LAN 直连、UDP 打洞、加密中继三级回退，密钥经 X25519 + AES-256-GCM 每会话协商，中继节点不持会话密钥。经 DSH 插件市场或 npx 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- peer/host/client 三角色：双向组网、1→N 共享、N→1 挂载
- 零公网 IP：LAN 直连 → UDP 打洞 → E2EE 中继的 1 秒无缝回退
- X25519 + AES-256-GCM 端到端加密，网关不持会话密钥
- 手机 PWA 与锁屏 Web Push，支持自托管中继网关（Docker 部署）

## 适用场景

- 在多台电脑间组网共享 DSH 会话，无需公网 IP
- 通过手机 PWA 远程查看与操控家中/服务器上的会话
- 团队自托管中继网关统一管理成员设备准入

## 场景标签

 · 领域:开发者工具/网络与远程访问

## 证据(README 行号)

> L3:  One DeepSeek Harness plugin, three roles — built for cross-machine peer mesh.
> L20: **What is dsh-zen-remote?** An open-source plugin for DeepSeek Harness that links your computers into an end-to-end

## 星数曲线

```mermaid
xychart-beta
    title "KyoMio/dsh-zen-remote 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-19", "2026-11-21", "2026-11-26", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 18 --> 42
    line [20, 28, 29, 30, 31, 32, 38, 40]
```

2026-11-07 20 → 2026-12-07 40（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `ec0b2a1b0e49` · [字段定义](../../DATASET.md)*
