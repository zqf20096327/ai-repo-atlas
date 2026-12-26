# rainer-sharp/Ai-Swarms.net

⭐ 17 · Go · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/rainer-sharp/Ai-Swarms.net) · 个人维护

**把多台机器上的本地模型组成 OpenAI 兼容的 P2P 模型群**

用 Go（libp2p）编写的运行时：将运行 Ollama、llama.cpp、vLLM 或 LM Studio 的多台计算机组成去中心化的模型群，节点经 NAT 穿透在互联网上互相发现，无中心服务器。对外暴露单一 OpenAI 兼容端点（127.0.0.1:7711/v1，模型名 swarmainet），按草稿-异族模型审查-修订等协作模式调度各节点模型，响应标注各模型贡献。区分 LLM 群与 agent 框架。协议 0.1，尚处原型阶段，Linux/macOS/Windows 提供安装脚本与预编译包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 OpenAI 兼容端点聚合全部节点模型，含工具调用
- 节点经 hole punching 跨 NAT 互联，支持私有/群组/开放三种网络
- 请求级隐私控制：本地专用/信任圈/公开分级可见
- 节点可为他人计算设时间窗、GPU 与温度上限及剩余电力条件

## 适用场景

- 把家里和办公室的多台设备组成本地模型接入点
- 为俱乐部或团队建立无中心服务器的共享模型网络
- 用多个小型本地模型组合完成编码、计算与图像任务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L22: **Local language models form a team – across computers, sites and people.** AI-Swarms.net connects the computers on
> L50: **An LLM swarm, not an agent swarm.** “AI swarm” usually means a framework in which one program steers several agen
> L56: - **One endpoint for all models:** OpenAI-compatible API at `http://127.0.0.1:7711/v1` for Open WebUI, IDEs and cod

## 星数曲线

```mermaid
xychart-beta
    title "rainer-sharp/Ai-Swarms.net 星数(近 6 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 18
    line [3, 11, 15, 16, 17, 17]
```

2026-12-20 3 → 2026-12-26 17（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ccd9237e2809` · [字段定义](../../DATASET.md)*
