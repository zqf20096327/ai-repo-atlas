# MorpheusAIs/Morpheus-Lumerin-Node

⭐ 26 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/MorpheusAIs/Morpheus-Lumerin-Node) · [官网](https://mor.org) · 组织维护

**通过桌面聊天访问 Morpheus 去中心化 LLM 网络的节点**

由 proxy-router、Electron 桌面应用（MorpheusUI）、CLI 客户端与独立 router 二进制组成：router 监听 BASE 链上合约事件，在模型提供方与消费方之间建立安全会话并路由 prompt 与推理结果；消费方质押 MOR 开启会话后发送 prompt 并接收推理输出。v7 引入两段式 TEE 信任链（Intel TDX SecretVM、TLS pinning、GPU attestation）。消费端首次启动会下载 router、llama.cpp 与 tinyllama 演示模型及 IPFS 节点。使用需持有 MOR 与 BASE 上的 ETH。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- proxy-router 监听链上事件并在消费方与提供方之间路由 prompt 与推理
- Electron 桌面聊天应用（.dmg/.AppImage/.exe 安装包）与 CLI 客户端
- v7 两段式 TEE 信任链：consumer→P-Node 与 P-Node→后端 LLM 的远程证明
- 提供 Railway 部署路径与面向 provider 的 headless 二进制

## 适用场景

- 作为消费方在 Morpheus 网络上购买模型推理服务并桌面聊天
- 作为提供方注册自有模型并通过竞价接单
- 通过 API 以开发者方式接入 Morpheus 网络

## 场景标签

`推理引擎` `模型网关` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L24: - Lumerin `proxy-router` — background process that monitors blockchain contract events, manages secure sessions bet
> L33: 2. The proxy-router talks to and listens to the blockchain; it routes prompts and inference between providers' mode

## 星数曲线

```mermaid
xychart-beta
    title "MorpheusAIs/Morpheus-Lumerin-Node 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-14", "2027-01-01", "2027-01-02"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-12-04 24 → 2027-01-02 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `ec702652514b` · [字段定义](../../DATASET.md)*
