# KyoMio/dsh-zen-remote

⭐ 44 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/KyoMio/dsh-zen-remote) · [官网](https://zen-remote.com) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供零公网 IP 加密组网与手机 PWA 远程操控**

DeepSeek Harness 的插件，将多台电脑通过 UDP 打洞与端到端加密中继（X25519 + AES-256-GCM）连成虚拟网状网络，无需公网 IP，支持 peer/host/client 三种角色；同时提供手机 PWA 远程访问、锁屏 Web Push 推送、会话挂载共享（双向或 1→N/N→1 配对）与自托管中继网关。通过 DSH 插件页或 npx 安装，MIT 许可，依赖 DeepSeek Harness 0.1.7–0.2.x 与 Node。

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

- 三种角色：peer 双向网状组网、host 会话对外共享、client 最多挂载 8 台主机
- LAN 直连 / UDP 打洞 P2P / E2EE 网关中继三级传输路径，1 秒无缝回退
- 手机 PWA 远程会话列表与锁屏 Web Push 推送
- 自托管网关（Docker 部署），中继端不持有会话密钥

## 适用场景

- 多台电脑间共享并挂载 DeepSeek Harness 会话
- 在手机上远程查看与操作 DSH 会话并接收推送
- 团队内自建中继网关组网，机器不出公网

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L20: **What is dsh-zen-remote?** An open-source plugin for DeepSeek Harness that links your computers into an end-to-end
> L3:  One DeepSeek Harness plugin, three roles — built for cross-machine peer mesh.

## 星数曲线

```mermaid
xychart-beta
    title "KyoMio/dsh-zen-remote 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-26", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 27 --> 44
    line [28, 29, 30, 31, 32, 38, 40, 41, 42, 43, 43]
```

2026-11-18 28 → 2026-12-17 43（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e9d0f855932b` · [字段定义](../../DATASET.md)*
