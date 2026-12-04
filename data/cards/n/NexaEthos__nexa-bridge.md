# NexaEthos/nexa-bridge

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/NexaEthos/nexa-bridge) · [官网](https://agora.nexaethos.com) · 组织维护

**让 NAT 后本地模型经 OpenAI 兼容代理接入 Nexa Agora**

Rust 工作区，在本地的模型服务器（vLLM/Ollama/LM Studio/llama.cpp）前放置 OpenAI 兼容反向代理，并通过出站 WSS 隧道连接云端平台，机器无需开放端口。提供 macOS/Windows/Linux 桌面应用（凭据存系统钥匙串）、Linux 服务器一键安装脚本（systemd 服务）与 nexa-bridge CLI。支持跨计算机故障转移与多模型服务器负载均衡（rendezvous 哈希会话亲和、上下文适配、熔断器）。声明处于 pre-1.0，签名的安装包与跨平台验收矩阵尚未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容代理 + 出站隧道，机器在 NAT 后无需开放端口
- 跨计算机故障转移与多服务器负载均衡（会话亲和、上下文适配、熔断器）
- 桌面应用凭据存于系统钥匙串；Linux 一键安装脚本并校验 checksum
- nexa-robot 以只读方式配对 Arduino Q 板/ROS 2 机器人（preview）

## 适用场景

- 把 NAT 后的家庭 GPU 工作站的本地模型暴露给 OpenAI API 兼容平台
- 多台异构机器（多 GPU 服务器、工作站、Mac）共同承载同一模型并自动转移故障
- 在 Linux GPU 服务器上通过 SSH 一条命令完成桥接部署
- 让机器人/开发板以只读方式向工作区上报观测数据

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L23: A small, fast **Rust** workspace that puts an OpenAI-compatible proxy in front of your local model server (vLLM,
> L161: > **Status: pre-1.0.** The proxy, authentication, health checks, multi-device load balancing, `/_node/*`

## 星数曲线

```mermaid
xychart-beta
    title "NexaEthos/nexa-bridge 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b3edf8417419` · [字段定义](../../DATASET.md)*
