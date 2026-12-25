# virtuehearts/ceti-node

⭐ 26 · Python · 推送 2026-12-23 · [GitHub](https://github.com/virtuehearts/ceti-node) · [官网](ceti.darknet.ca) · 个人维护

**本地运行的 P2P AI 节点：检索式回答、agent 与签名账本**

以 Python 发布（约 81 MB zip）的本地节点软件，回答由本地事实库、AIML、向量记忆等多层存储编译而成，目标是服务期零 token 消耗；节点之间通过对等网络与 Tor 选举发现共享签名事实，每次写入记录哈希链签名账本。内置 Mya agent（终端/文件/编辑器/路由架）、PocketTTS 语音、代码工作区与 QEMU 沙箱编码 agent。主测试环境为 Windows + 6 GB 显存的 RTX 3060，支持 Linux/macOS/Windows，标准库实现，无构建步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 多层本地存储（事实库/AIML/向量记忆/签名数据集）编译回答，EmbeddingGemma 768 维向量检索
- 每次写入生成签名哈希链账本事件，回答附来源 trace
- Mya agent 支持 OpenAI 兼容端点的路由架，API key 默认 unset、本地 0600 保存
- 节点经 Tor .onion 地址做 P2P 发现，社区链运行在 Bitcoin 与 regula_core 上

## 适用场景

- 在本地硬件上运行不依赖云端的对话与知识节点
- 让 agent 在 VM 沙箱内执行编码任务并经独立验证器确认
- 在节点之间点对点共享经签名验证的知识

## 场景标签

`RAG` `聊天机器人` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: CETI is a local brain that answers from what it knows, instead of a model guessing in the moment. The model is the 
> L86: **Peer to peer is built in.** The Node tab is the network: Lobby, Peers, Private chat, Files, Jobs, Transfers, Serv
> L95: - **Every tier answers at once.** Facts, AIML cassettes, vector memory, your library, signed datasets — the ladder 

## 星数曲线

```mermaid
xychart-beta
    title "virtuehearts/ceti-node 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-05", "2026-12-18", "2026-12-25"]
    y-axis "stars" 18 --> 27
    line [19, 22, 25, 26, 26]
```

2026-11-26 19 → 2026-12-25 26（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `bc16a454a5bb` · [字段定义](../../DATASET.md)*
