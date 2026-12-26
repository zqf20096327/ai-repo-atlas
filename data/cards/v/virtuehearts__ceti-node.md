# virtuehearts/ceti-node

⭐ 26 · Python · 推送 2026-12-24 · [GitHub](https://github.com/virtuehearts/ceti-node) · [官网](ceti.darknet.ca) · 个人维护

**本地 P2P 问答节点：用本地模型与向量记忆回答并组网共享**

一个以 Python（标准库为主）分发的本地节点软件：聊天默认走本地 GGUF 模型，回答由事实库、AIML、向量记忆（EmbeddingGemma 嵌入）等多层本地存储与模型组合生成，并附记忆溯源与签名账目；节点之间经 Tor onion 地址组成 P2P 网络，互传签名事实。内置 Mya 工具 agent、VM 沙箱编码控制台、TTS 语音（PocketTTS）与 Hugging Face 模型下载页。测试以 Windows + 6 GB RTX 显卡为主。面向希望在自有设备上运行、且不带账号体系的个人用户。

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

- 本地多层存储（事实/AIML/向量记忆）与模型组合生成回答，附记忆溯源
- 节点间经 Tor onion 地址 P2P 发现与签名事实共享
- 支持从 Hugging Face 下载 GGUF 模型到 models/ 目录
- 内置 Mya 工具 agent 与 VM 沙箱编码控制台

## 适用场景

- 在自己的电脑上跑本地模型聊天并让回答带知识溯源
- 把自有节点接入 P2P 网络与他人交换签名事实
- 用内置 agent 在沙箱里执行编码任务

## 场景标签

`聊天机器人` `RAG` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L19: CETI is a local brain that answers from what it knows, instead of a model guessing in the moment. The model is the 
> L99: |**Models tab**|The model hub. Browse Hugging Face collections (default: `chwoo/uncensored-models`) and download GG
> L125: **Peer to peer is built in.** The Node tab is the network: Lobby, Peers, Private chat, Files, Jobs, Transfers, Ser

## 星数曲线

```mermaid
xychart-beta
    title "virtuehearts/ceti-node 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-05", "2026-12-18", "2026-12-26"]
    y-axis "stars" 18 --> 27
    line [19, 22, 25, 26, 26]
```

2026-11-27 19 → 2026-12-26 26（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `59b1152c89e2` · [字段定义](../../DATASET.md)*
