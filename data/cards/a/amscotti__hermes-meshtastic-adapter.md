# amscotti/hermes-meshtastic-adapter

⭐ 10 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/amscotti/hermes-meshtastic-adapter) · 个人维护

**将 Hermes Agent 接入 Meshtastic LoRa mesh 的平台插件**

该插件作为 Hermes Agent 平台与 Meshtastic LoRa mesh 之间的桥接层：接收 mesh 节点的纯文本消息并转发到 Hermes 会话（DM 建独立会话、频道广播建共享会话），回复按 170 字节等分块经 LoRa 回传，附 SNR/RSSI 信号标签。通过 USB 串口或 TCP 连接网关节点，提供列节点、查信号、发消息、读遥测等 13 个 Hermes 工具，遥测/位置/信号历史存 SQLite 并支持保留期与行数上限。安装方式为 git clone 复制到 Hermes 插件目录后启用，v1 不含 BLE 支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DM 独立会话、频道共享会话的双向桥接，长回复分块并带 SNR/RSSI
- 13 个 Hermes mesh 工具（列节点/查信号/发消息/遥测/traceroute 等）
- SQLite 存储遥测、位置与信号历史，支持保留期与行数上限
- 频道广播可选开启并要求 XEdDSA 签名验证节点公钥

## 适用场景

- 通过 Meshtastic 手机 App 在 LoRa mesh 上与 Hermes agent 对话
- 无互联网覆盖场景下用 LoRa 收发 agent 消息与遥测
- 运维 mesh 网络时查询节点信息、信号质量与路由

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: `hermes-meshtastic-adapter` is a Hermes Agent platform plugin that connects Hermes to a Meshtastic LoRa mesh. It rec
> L19: - Bridges Meshtastic text messages into Hermes Agent.
> L24: - Exposes mesh tools for listing nodes, checking node info, reading signal quality, sending mesh messages, and quer

## 星数曲线

```mermaid
xychart-beta
    title "amscotti/hermes-meshtastic-adapter 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-14"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-13 10 → 2026-12-14 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `fb40a325841a` · [字段定义](../../DATASET.md)*
