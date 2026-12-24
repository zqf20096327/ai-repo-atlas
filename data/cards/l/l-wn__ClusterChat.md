# l-wn/ClusterChat

⭐ 69 · JavaScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/l-wn/ClusterChat) · [官网](https://clusterchat.io) · 个人维护

**把一个 LLM 拆分到多个浏览器/终端节点上联合推理的 P2P 聊天工具**

ClusterChat 在浏览器（WebGPU）与 CLI 节点之间通过 WebRTC 分割执行模型：将 embedding、transformer 块与 LM head 划分为连续层段分配给各节点，逐 token 以流水线方式传输激活。支持直接从 Hugging Face 加载并在线量化到 q8，层段冗余容错节点掉线，最多 64 个节点共享分页 int8 KV 缓存与前缀缓存，结合 MTP 投机解码。CLI 可在本地暴露 OpenAI/Anthropic 兼容 API 供编码 agent 调用。聊天记录存于各用户浏览器 IndexedDB，邀请码存于 URL 片段不发给信令服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型层段在节点间流水线执行，输出与分割方式无关且逐位一致
- 层段重叠冗余 + 无固定主机，节点中途掉线可恢复生成
- 本地暴露 OpenAI 与 Anthropic 兼容 API，可接入编码 agent
- 邀请码存于 URL fragment，默认经中继转发以隐藏节点 IP

## 适用场景

- 多台设备的显存合并起来在浏览器里跑大模型
- 为本地编码 agent 提供集群推理的 API 桥接
- 无固定服务器、节点可动态加入退出的自组网推理

## 场景标签

`聊天机器人` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L7: Distributed LLM inference across browsers and terminals over WebGPU and WebRTC. Pool VRAM across multiple machines t
> L54: ClusterChat splits a model into sequential positions (embedding, transformer blocks, and LM head) and distributes c

## 星数曲线

```mermaid
xychart-beta
    title "l-wn/ClusterChat 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-19", "2026-12-24"]
    y-axis "stars" 56 --> 70
    line [57, 58, 63, 64, 65, 69, 69]
```

2026-11-25 57 → 2026-12-24 69（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `69dd46971de2` · [字段定义](../../DATASET.md)*
